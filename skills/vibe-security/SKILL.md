---
name: vibe-security
description: "Pre-launch checklist for an AI-built ('vibe-coded') web app — Cursor, Lovable, Bolt, v0, Replit or Claude Code output. Fast pass over 54 config-level checks: leaked keys and public env prefixes, RLS and public data APIs, validation and headers, OWASP LLM Top 10, dependency and MCP pinning, deploy hygiene. Use for 'is my app safe to ship', 'audit this AI-built app', or a launch-readiness check. For exploit tracing and reachability proof, use security-review; for Go, go-audit."
license: MIT
---

# vibe-security

54 checks over seven areas, ordered by damage per minute: leaked keys first, then who can read what. Verify each against the code and where possible a running app; mark dashboard-only checks `[manual]`. Default read-only: audit and report, patch only when asked. Never print secret values; mask them as `first6***`.

A found live secret stops the sweep: report it, rotate before anything else (fix cause → new key → deploy → revoke old).

## Map

1. Stack and host: framework (`next.config`, `vite.config`, `app.json`), package manager, deployment config (`vercel.json`, `Dockerfile`, `fly.toml`), git remote.
2. Data layer: ORM/client (`lib/db`, `supabase/`), migrations, whether a client-side data API (Supabase, Firebase, PostgREST) is exposed.
3. Entrypoints: route handlers, server actions, API routes, edge functions, cron/webhook paths.
4. Trust boundaries: request body/query/header, uploads, third-party webhooks, and model input/output.
5. AI surfaces: model SDK calls, tools/function calls, RAG stores, MCP/skills configs.

Completion: one paragraph — what ships, what it exposes, where attacker data enters, which data API answers unauthenticated.

## 1. Secrets and keys

```bash
grep -rnoE "(NEXT_PUBLIC|VITE|EXPO_PUBLIC)_[A-Z0-9_]+" --exclude-dir=node_modules --exclude-dir=.next --exclude-dir=dist --exclude-dir=build --exclude-dir=.git . | sort -u
grep -rln --include=*.ts --include=*.tsx --include=*.js --include=*.jsx '"use client"' . | xargs -r grep -nE "process\.env\.[A-Z_]*(SECRET|KEY|TOKEN)|dangerouslyAllowBrowser"
git check-ignore -v .env .env.local; git ls-files | grep -E '(^|/)\.env'; git log --all --oneline -- .env .env.local
grep -rEnIo "(sk_live_|sk-proj-|sk-ant-|service_role|ghp_|glpat-|xox[baprs]-|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY|postgres(ql)?://[^:]+:[^@]+@)" --exclude-dir={node_modules,.git} .
```

Also scan the build: `npm run build && grep -rE "sk_live_|service_role|PRIVATE_KEY" .next dist build out 2>/dev/null`. Use `gitleaks detect --no-banner -v` for git history when installed.

- Public-prefixed vars hold only URLs, IDs, publishable keys, flags. Secret vars drop the prefix and move to a server route.
- `.env` ignored by a matching rule, untracked, and absent from `git log --all`; `.env.example` committed with names only.
- Anything committed, logged, screenshotted or pasted into a chat was rotated: provider dashboard shows a revoked old key and a newer creation date. `[manual]` usage/spend dashboard check.
- Distinct keys per environment and per provider; narrow scope; spending limit set. `[manual]`
- Secret scanning and push protection enabled on the repo. `[manual]`

## 2. Authentication and access control

Read every entrypoint for a server-side session check; UI guards (`if (!user) return <Login/>`) do not count.

- Session check in the handler, not only middleware on a subset of paths (mux ordering, `matcher`, route-group layouts).
- Ownership on every record lookup: query carries `user_id`/`tenant_id` from the session. IDOR test: sign in as A, request B's id — expect 404, not 200. Prove with a second account or a seeded token.
- Role checks inside the handler; client-side `isAdmin` flags are display only.
- Rate limits on login, signup, password reset.
- Cookies: `HttpOnly`, `Secure`, `SameSite=Lax|Strict`; no session token in `localStorage`.
- Webhooks verify the provider signature over the raw body before any side effect (`stripe.webhooks.constructEvent` etc.).
- Cron/scheduled routes require a secret header and reject anonymous calls.

Completion: each entrypoint has authz verdict and, for IDOR, a two-account proof or a stated blocker.

## 3. Database and RLS

For Supabase/Postgres exposed through PostgREST:

```sql
select schemaname, tablename, rowsecurity from pg_tables where schemaname='public' order by rowsecurity, tablename;
select tablename, policyname, cmd, roles, qual from pg_policies where schemaname='public' order by tablename;
select n.nspname, p.proname from pg_proc p join pg_namespace n on n.oid=p.pronamespace where p.prosecdef and n.nspname='public';
```

- `rowsecurity = f` on any user table is a finding; policies exist per operation actually used, not select only.
- `using (true)` on user data; policies missing the ownership predicate `(select auth.uid()) = user_id`.
- `SECURITY DEFINER` functions: pinned `search_path`, reviewed body.
- `service_role`/secret key only in server code (`grep -rn service_role` outside node_modules).
- Storage buckets private with their own policies.
- Queries parameterized — flag template literals or `+` fed into `query(`/`from(`/`rpc(`.
- Restore tested at least once. `[manual]`

Prove isolation: query user A's row with user B's JWT; expect empty, not error-only.

## 4. Input and output

- Every mutating route parses its body against a schema (zod/valibot) before use; unvalidated `await req.json()` / `request.formData()` is a finding.
- Max lengths on strings, max bytes on bodies, max items on arrays.
- Uploads: allowlisted extensions, server-generated names, size cap, stored off the web root or in a bucket, not executed or rendered inline.
- User and model content rendered as text; `dangerouslySetInnerHTML`, `v-html`, `innerHTML`, `|safe` on untrusted data is a finding. Sanitize if HTML is required.
- CORS: explicit origins, never `*` with credentials; check preflight and `Allow-Credentials`.
- Headers: CSP, `X-Content-Type-Options: nosniff`, `frame-ancestors`, `Referrer-Policy`, HSTS in production.
- Errors return generic messages; no stack traces, SQL, file paths or upstream response bodies to clients.

## 5. AI features (OWASP LLM Top 10 2026)

Flat reference; each maps to a check against model calls and agent tools.

| # | Check | Look for |
| --- | --- | --- |
| LLM01 | Untrusted text labeled as data; output schema-validated | page/file/email/ticket text concatenated into instructions; `JSON.parse(reply)` without parse; delimiter tags + schema `safeParse` |
| LLM02 | Prompt holds only data the current user may see | unscoped query results in the system prompt |
| LLM03 | Narrowest tools, run as the user, approval for destructive | raw SQL/fetch/admin tools, no arg schema, no allowlist, no confirm step |
| LLM04 | Models, MCP servers, skills, plugins pinned and verifiable | `@latest`, unpinned model ids, unread skill/MCP config |
| LLM05 | Retrieval/fine-tune input reviewed, author known | user-uploaded corpora auto-ingested |
| LLM06 | Rate limit, input/output caps, timeout, spend limit | no caps around the model call |
| LLM07 | Grounded answers, human check for high stakes | free-form claims with no sources |
| LLM08 | Prompts/tool descriptions hold no secrets or access rules | key or policy text inside the system prompt |
| LLM09 | Retrieval filtered by user/tenant | vector search without `user_id`/`tenant_id` filter |
| LLM10 | Model output never reaches shell, `eval`, raw HTML, string-built SQL | `exec`, `eval`, `dangerouslySetInnerHTML`, `query(\`...${reply}\`)` |

## 6. Dependencies and supply chain

- Each `package.json` entry explainable; no typosquat or hallucinated package (check the registry, owner, age, downloads).
- Lockfile committed; CI/installs use `npm ci`, `pnpm i --frozen-lockfile`.
- `npm audit --audit-level=high` clean or accepted with a reason.
- Dependabot/Renovate or equivalent alerts on. `[manual]`
- MCP servers, skills and editor extensions read before install; pinned exact versions, not `npx -y pkg@latest`.
- Models loaded from non-executable formats (`safetensors`), not pickle.

## 7. Deploy and hosting

- HTTPS only with an HTTP→HTTPS redirect; no mixed-content secrets.
- Env vars set in the host dashboard, not the repo.
- Preview deployments protected (auth wall) or using test data only.
- Production: debug off, verbose logging off, source maps not public, framework banner off. `[manual]`
- Admin/internal paths require sign-in, not merely unlinked or `noindex`.
- Alerts for errors, failed logins, spend spikes. `[manual]`
- `/.well-known/security.txt` with a contact; incident owner and steps written down. `[manual]`

## Report

```
## Verdict
Ship / ship after fixes / do not ship — counts by severity.

## Findings            (worst first)
[SEV] check-id class — file:line
  Proof:   command run, response seen, or two-account result   (verified | unverified)
  Why:     impact in one sentence.
  Fix:     concrete change — file, function, config key.

## Checked clean
Checks walked with nothing found; commands run and their results.
Absence of findings is evidence only when listed here.

## Manual checks
[manual] items with the dashboard or test to confirm.

## Coverage gaps
Tools missing, unauthenticated surface not reachable, infra/third-party untested.
```

Severity: critical — pre-auth access to another user's data, injected secret on a public surface, open RLS on user data. High — post-auth IDOR, leaked key, unverified webhook, missing server-side auth. Medium — missing rate limit/validation/headers with a plausible path. Low — hygiene with security relevance.

Test only apps you own; use harmless strings (`PWNED`), never live payloads or third-party systems. This baseline lowers risk, it does not prove safety.
