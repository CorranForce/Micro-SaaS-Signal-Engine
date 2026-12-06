# Code Review 2026-12-06

## Summary

Micro-SaaS Signal Engine turns a niche into B2B micro-SaaS ideas and launch kits. The stack is Next.js 15 App Router, React 19, TypeScript, Tailwind, the Gemini API, and optional Supabase, Resend, and GoDaddy calls. This review covers commit `18790a97aefda8e344161e1341e9ef17bf1a109b` on `main` (Allen Davis, 2026-11-08). The repo is public.

Counts: 4 critical, 5 high, 8 medium, 5 low.

`.gitignore` ignores `.env` and `data/`. `.env.example` has empty placeholders. No live API key, private key, or `.env` file is in the working tree. No build output or large binary is committed. Email and PDF markup are escaped. Settings reads and writes check the signed session on the server.

## Status of fix.md from 2026-11-24

`fix.md` is on branch `cursor/add-fix-md-audit-a671` at commit `80d5f4b` (2026-11-24). That branch is this same tree plus the report. Open pull request 2. None of its items are fixed.

- Next.js npm audit critical: still open. `npm audit --package-lock-only` now reports 2 critical, 9 high, and 9 moderate (20 total). The November note had 1 critical and 7 high.
- Hardcoded default encryption secret: still open at `app/lib/encryption.ts:5`. Rotate anything encrypted with it.
- No CI and no branch protection: still open. There is no `.github/workflows` directory. The ruleset list for this repo is empty. The branch protection endpoint was not readable with this token.
- No LICENSE file: still open.
- `package.json` name `ai-studio-applet`: still open at `package.json:2`.
- Fixed: none.
- New: every other row below. Those issues were already in this commit. The November note did not list them.

## Findings

| ID | Severity | Location | Issue | Fix |
| --- | --- | --- | --- | --- |
| C1 | Critical | `app/actions.ts:736` | `loginUser` treats several hardcoded plaintext passwords as valid for the operator email even when the stored hash does not match. `getUsers` always creates that account. A caller who knows the default operator email can open an operator session. On a mismatch the handler rewrites the stored hash to the password that was just accepted. Also flagged by White-Hat. | Delete the plaintext password branch. Accept a login only when `verifyPassword` returns valid. Rotate the operator password. Do not commit replacement passwords. |
| C2 | Critical | `app/db.ts:29` and `app/db.ts:58` | `getUsers` writes a scrypt password hash that is committed in source. If the operator row is missing it inserts that hash. If the row exists with any other hash it overwrites it. `scripts/create-operator.mjs` cannot stick. The same hash is still in git history at `data/users.json` in commits `1e9dafa` and `22518be`. Also flagged by White-Hat. | Remove the constant and both write paths. Provision the operator only out of band. Rotate the operator password. Purge `data/users.json` from history and tell every clone to re-clone. |
| C3 | Critical | `app/api/secrets/seed/route.ts:4` | `POST /api/secrets/seed` has no auth. It copies `GEMINI_API_KEY`, `RESEND_API_KEY`, GoDaddy keys, and `APOLLO_API_KEY` into `secret_keys`. The response lists which names were present and returns database error text. This route was removed in July and later restored without a gate. `supabase_schema.sql` does not create `secret_keys` or enable RLS on it. Also flagged by White-Hat. | Delete the route. Keep those secrets in the host environment only. If a seed remains, require an operator session and do not return upstream error text. |
| C4 | Critical | `package.json:24` and lockfile `next@15.5.20` | `npm audit --package-lock-only` reports 2 critical, 9 high, and 9 moderate issues. Critical packages are direct `next` and transitive `cross-spawn`. Next advisories include unauthenticated remote code execution in the image optimizer, server action denial of service, and server action SSRF. This app exposes many server actions. High packages include direct `postcss` plus `sharp`, `dompurify`, `js-yaml`, `nanoid`, `ws`, `brace-expansion`, `browserslist`, and `source-map-js`. Also flagged by White-Hat. | Upgrade `next` and the other flagged packages to versions the audit no longer flags. Rerun `npm audit --package-lock-only`. Commit the updated lockfile. |
| H1 | High | `app/api/cron/agent/route.ts:4` and `app/api/cron/agent/route.ts:19` | `GET /api/cron/agent` has no auth. `vercel.json:4` calls it every hour. `instrumentation.ts:12` also fetches `http://localhost:3000/api/cron/agent` with no secret. The handler reads every `secret_keys` row, sends metadata to Gemini, and returns `error.message` to the caller. `app/lib/supabase.ts:17` prefers `SUPABASE_SERVICE_ROLE_KEY`, which bypasses RLS, on this public route. Also flagged by White-Hat. | Require `Authorization: Bearer` with `CRON_SECRET`, compared in constant time. Fail closed when the secret is unset. Remove the in-process cron on serverless. Log database errors on the server and return a generic body. Do not use the service role key from a public route. |
| H2 | High | `app/lib/encryption.ts:5` and `app/lib/encryption.ts:11` | `getSecretKey` falls back to a hardcoded string when `SESSION_SECRET` is missing. The key is a slice of base64, not the raw digest. `encrypt` uses AES-256-CBC with no authentication tag, so ciphertext can be altered. `app/security.ts:31` already fails closed in production and `app/security.ts:214` already provides AES-256-GCM. The seed route uses the weak helper. Also flagged by White-Hat. | Delete `app/lib/encryption.ts`. Call `encryptSecret` and `decryptSecret`. Rotate every value written by the old helper. |
| H3 | High | `app/actions.ts:198`, `app/actions.ts:926`, `app/actions.ts:1479`, `app/security.ts:157` | `searchSaaSIdeas`, `runDeepThinkingAnalysis`, `generateLaunchKit`, `chatWithAgent`, `getRealtimeSuggestions`, and `checkDomainAvailabilityAction` do not require a session. They spend Gemini quota, and the domain action can spend GoDaddy quota. `chatWithAgent` at `app/actions.ts:957` accepts any `taskType` that starts with `gemini-` as a model id. The limiter stores hits in process memory and keys them off the first `X-Forwarded-For` hop, which a client can set. Cold starts wipe the map. | Require a session for paid calls. Allow only ids from `GEMINI_ENGINES`. Rate limit on the platform client IP in a shared store. |
| H4 | High | `app/actions.ts:378` | When Gemini throws, `searchSaaSIdeas` returns `success: true` with fabricated ideas. The same pattern is at `app/actions.ts:461`, `app/actions.ts:689`, and `app/actions.ts:977` for audits, launch kits, and chat. The UI presents sample copy as a completed scan. Model defaults in `app/actions.ts:45` are `gemini-3.8-flash`, while the README still says `gemini-flash-latest`. A bad model id takes the silent fallback path. | Return `success: false` and the real error. If a sample stays, label it as sample data in the payload and in the UI. Point defaults at model ids the key can call. |
| H5 | High | `supabase_schema.sql:32` and `app/actions.ts:1412` | The only RLS policy is anon `INSERT` with `WITH CHECK (true)`. Anyone with the anon key can insert rows and set `user_email` to any address. There is no `SELECT` policy, but `syncToSupabaseAction` reads names with that same anon key. Sync fails under the documented policy. Opening `SELECT` for anon so sync works would expose saved ideas and emails. Also flagged by White-Hat. | Use Supabase Auth and policies that allow insert and select only for the signed-in user. Stop writing with the shared anon key. |
| M1 | Medium | `app/db.ts:6` and `package.json:8` | Users, settings, and the dev app secret live under `data/` on local disk. A serverless disk is ephemeral, so logins and encrypted settings disappear or reset. `next start -p 3000` ignores `PORT` and does not bind `0.0.0.0`. | Move users and settings to Supabase as described in `SUPABASE_MIGRATION.md`. Start with the platform port on `0.0.0.0`. |
| M2 | Medium | no `.github/workflows`, no test files | Nothing runs lint, build, router check, or `npm audit` on push. There is no test suite. Rulesets on `main` are empty. A `pages/` directory or a bad lockfile can merge. Also flagged by White-Hat. | Add a workflow for `npm ci`, `npm run check:router`, `npm run lint`, `npm run build`, and `npm audit --package-lock-only`. Require that check before merge. Add tests for login, the operator gate, and the cron auth failure. |
| M3 | Medium | `app/security.ts:80` and `app/actions.ts:146` | `verifySessionToken` checks the HMAC and a 30 day `iat` only. It does not check that the user still exists. Logout only deletes the cookie. Password changes do not revoke tokens. The same secret encrypts settings, so rotating it to kill sessions also makes stored credentials undecryptable. Production cookies use `SameSite=None`. Also flagged by White-Hat. | Add a per-user token version and check it on each request. Use a separate encryption key. Keep `SameSite=None` only for the iframe host that needs it. |
| M4 | Medium | `app/page.tsx:408` and `app/page.tsx:364` | The settings panel is shown when the browser email equals a hardcoded address, not `OPERATOR_EMAIL`. A custom operator never gets the panel. `localStorage` key `session_user` is painted as the current user before `getSessionUser` returns. | Drive the panel from the server session. Do not hardcode the operator email. Do not treat `localStorage` as authentication. |
| M5 | Medium | `app/actions.ts:1547` | With no GoDaddy result, the action treats a DNS miss as "available". Many registered domains have no public A or NS records from this host. The action is also unauthenticated, so it can be used as a DNS oracle. | Require a session. Return unknown when the registrar call fails. Do not equate "no DNS answer" with "for sale". |
| M6 | Medium | `app/actions.ts:835` and `app/actions.ts:1208` | `registerUser` returns the raw Supabase error, which can reveal whether an email exists. `sendLaunchKitEmail` returns the raw Resend body to the client. | Map provider errors to fixed messages. Log the provider body on the server only. |
| M7 | Medium | `README.md` and `Enhancements.md` | The docs say the cron route, `instrumentation.ts`, `vercel.json`, and the encryption fallback were removed, and that Gemini defaults are `gemini-flash-latest`. The code has those routes again, and `app/lib/gemini-engines.ts:18` defaults to `gemini-3.8-flash`. Operators will trust a security posture the tree does not have. | Update the docs to match the tree, or delete the restored routes and point models at the documented ids. |
| M8 | Medium | repo root, no `LICENSE` | The repo is public and has no license file. Readers cannot tell what reuse is allowed. | Add a `LICENSE` file with the terms you intend. |
| L1 | Low | `package.json:2` | The npm name is still the template name `ai-studio-applet`. The README clone steps use that directory name too. | Rename the package to match the repository. |
| L2 | Low | `bun.lock` and `package-lock.json` | Both lockfiles are committed, so installs can resolve different trees. There is no `.gitattributes`. `update_readme.py` and `update_readme_2.py` are one-off scripts in the root. | Keep one package manager and one lockfile. Add `.gitattributes` for text files. Move or delete the one-off scripts. |
| L3 | Low | `app/page.tsx` (2336 lines) and `app/actions.ts:760` | `page.tsx` still owns scan state, auth, settings, PDF export, and sync. `loginUser` and `registerUser` call `require("@supabase/supabase-js")` inside the function, so the import is hidden from the top of the module. | Keep splitting the page. Import the Supabase client at the top of `app/actions.ts`, or call the shared helper in `app/lib/supabase.ts`. |
| L4 | Low | `app/lib/launchkit-utils.ts:28` and `app/actions.ts:1319` | Fallback SQL interpolates `table.name` into `CREATE TABLE` with no quoting. Saved kits store `launch_kit` as a JSON string inside a JSONB column, so readers must parse twice. Saved ideas are also matched by name only at `app/page.tsx:1336`. | Quote identifiers or reject unsafe names. Store `launch_kit` as a JSON object. Key saved ideas by a stable id. |
| L5 | Low | `app/security.ts:140` and `package.json:25` | `verifyPassword` takes the scrypt cost from the stored hash with no upper bound. A crafted `users.json` can stall login. `node-cron` is a dependency again after a commit that dropped it, and `@types/node-cron` is the v3 types for a v4 package. | Cap the scrypt cost at the value `hashPassword` writes. Remove `node-cron` if the platform cron is the scheduler. |

## Quick wins

- Delete the plaintext operator password branch in `loginUser` and rotate that account.
- Remove the committed operator hash and the reset in `getUsers`. Purge `data/users.json` from git history.
- Delete `POST /api/secrets/seed` and require `CRON_SECRET` on `GET /api/cron/agent`.
- Delete the hardcoded key in `app/lib/encryption.ts` and use the AES-GCM helpers. Rotate stored secrets.
- Return `success: false` when Gemini fails.
- Upgrade `next` and the other audited packages, then rerun `npm audit`.
- Add a LICENSE file, rename the package, and add a CI workflow for lint, build, and audit.

## White-Hat Security

Source: White-Hat Security pass, Dec 6, 2026 (read-only).

Public. HEAD 18790a9 (Nov 8, 2026). npm audit: 2 critical, 9 high, 9 moderate.

- Critical. New. app/actions.ts:736-743. The operator account accepts four hardcoded fallback passwords in addition to the real one.
  - Fix: delete the fallback list today. Set a new operator password, rotate SESSION_SECRET to end old sessions, and treat the operator settings as possibly seen.
- Critical. Still open. package-lock.json (next 15.5.20, cross-spawn). Next.js has a critical Server Actions SSRF and DoS advisory.
  - Fix: upgrade next to the patched release and run npm audit fix, then rerun npm audit with --package-lock-only.

- High. New. app/api/secrets/seed/route.ts:5-44. POST /api/secrets/seed has no auth and copies server API keys into the Supabase secret_keys table with the service-role client.
  - Fix: delete this route, or require an operator session plus a CRON_SECRET check. Keep secrets in env vars only.
- High. New. app/api/cron/agent/route.ts:5-60. The cron route has no CRON_SECRET check, so anyone can trigger Gemini calls and read key names and counts.
  - Fix: compare the Authorization header to CRON_SECRET before any work, and return 401 otherwise.
- High. Still open. app/lib/encryption.ts:5. encrypt() falls back to a hardcoded default key when SESSION_SECRET is missing.
  - Fix: remove the default and throw when SESSION_SECRET is missing, the same way app/security.ts:31 does.
- High. New. app/db.ts:29 and app/db.ts:46-60. A hardcoded operator password hash is written back over the stored one on every start.
  - Fix: remove the default hash. Provision the operator once from an env var and never overwrite it at runtime.

- Medium. New. data/users.json in history (commit 1e9dafa). The operator email and a legacy unsalted SHA-256 password hash were committed to this public repo.
  - Fix: retire that password anywhere it is still used. Purge data/ from history with git filter-repo.
- Medium. New. supabase_schema.sql:32-34. The anon role can insert any row into saved_ideas, including a spoofed user_email.
  - Fix: insert from the server only, or require auth.uid() and set user_email from the session.
- Medium. New. app/lib/supabase.ts:15-19. The shared server client prefers the service-role key, so any unguarded route runs with RLS bypassed.
  - Fix: use the anon key by default. Create a service-role client only inside guarded server code.
- Medium. Still open. No .github/workflows and no branch protection on main.
  - Fix: add CI with npm audit and protect main with a required review.

- Low. New. firebase-applet-config.json in history (commit f638bec). A Firebase web API key is in history. These keys are public by design.
  - Fix: restrict the key to your domains and APIs in Google Cloud, or delete the unused project.
- Low. New. next.config.ts:3. No security headers or CSP are set.
  - Fix: add headers() with CSP, X-Frame-Options, Referrer-Policy and HSTS.
- Low. New. app/actions.ts:146. The session cookie uses SameSite=None on every non-localhost host.
  - Fix: use SameSite=Lax unless the app must run inside a cross-site iframe.
- Low. New. app/actions.ts:926. chatWithAgent passes user text straight to Gemini. No tools are attached, so risk is low.
  - Fix: keep model output rendered as text, and never give this chat tools or secrets.
