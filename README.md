# Agent Skills

Skills for Go work, UI, code and security review, Git workflow, and writing. Each skill is a directory under `skills/` with one instruction file, `SKILL.md` (`skills/humanize/SKILL.MD` is the exception), whose frontmatter carries a `name` and a `description`. That description is the selection surface: it names the task, its trigger words, and the sibling skills to route to.

## Quick routing

| Goal | Triggers | Start with |
| --- | --- | --- |
| Review a diff, patch, commit, or proposed change | `code review`, `diff`, `patch`, `commit` | [code-review](skills/code-review/SKILL.md) |
| Review, understand, or summarize a whole codebase | `grok`, `skim`, `understand`, `brief` | [review](skills/review/SKILL.md) |
| Find exploitable flaws and prove reachability | `vulnerabilities`, `injection`, `SSRF`, `authz bypass` | [security-review](skills/security-review/SKILL.md) |
| Check an AI-built web app before launch | `safe to ship`, `vibe-coded` | [vibe-security](skills/vibe-security/SKILL.md) |
| Audit Go code, tools, dependencies, or CVEs | `govulncheck`, `gosec`, `CVE` | [go-audit](skills/go-audit/SKILL.md) |
| Develop or maintain a Go project | `Go project`, `Go module`, `go test` | [go-dev](skills/go-dev/SKILL.md) |
| Build HTML components or pages in Go with gomponents | `gomponents`, `Node` | [gomponents](skills/gomponents/SKILL.md) |
| Build HTML components or pages in Go with templ | `templ`, `.templ` | [templ](skills/templ/SKILL.md) |
| Build a Go HTTP/web application | `net/http`, `middleware`, `SSE`, `WebSocket` | [go-web](skills/go-web/SKILL.md) |
| Build server-rendered interactive UI with inert-ui | `inert-ui`, `dialogs`, `popovers` | [inert-ui](skills/inert-ui/SKILL.md) |
| Build hypermedia-driven web apps with htmx 4 | `htmx`, `hx-get`, `hx-swap` | [htmx](skills/htmx/SKILL.md) |
| Choose a branch, release, or commit workflow | `branch workflow`, `release`, `thematic commits` | [thematic-git](skills/thematic-git/SKILL.md) |
| Write docs or instructions for agents | `write a skill`, `AGENTS.md`, `CLAUDE.md` | [writing-for-agents](skills/writing-for-agents/SKILL.md) |
| Rewrite prose in a human voice | `humanize`, `de-slop`, `add voice` | [humanize](skills/humanize/SKILL.MD) |

## Skills

### Go

- [go-dev](skills/go-dev/SKILL.md) — Go development workflow with habits tuned for agent token budgets: module layout, idioms, commands, diagnostics, generics, concurrency, testing, and profiling.
  - **Use when:** working in a Go codebase — building, testing, navigating modules, formatting, naming, handling errors, profiling, or reviewing goroutines.
  - **Triggers:** `Go project`, `module layout`, `go test`, `go build`, `idiomatic Go`, `generics`, `goroutine`, `concurrency`, `profiling`.
  - **Pairs with:** [go-web](skills/go-web/SKILL.md) for HTTP services; [go-audit](skills/go-audit/SKILL.md) for security review.
- [go-web](skills/go-web/SKILL.md) — Build and maintain Go web apps with `net/http`, HTML templates, static CSS and JavaScript assets, Server-Sent Events, WebSockets, middleware, sessions, databases, and browser/server integration.
  - **Use when:** writing HTTP handlers, routing, templates, SSE streams, WebSocket upgrades, authentication, CORS, CSRF, graceful shutdown, or integration tests.
  - **Triggers:** `Go web app`, `net/http`, `HTTP handler`, `Go template`, `SSE`, `WebSocket`, `middleware`, `session`, `CORS`, `CSRF`, `graceful shutdown`.
  - **Pairs with:** [go-dev](skills/go-dev/SKILL.md) for general Go workflow; [templ](skills/templ/SKILL.md) and [gomponents](skills/gomponents/SKILL.md) for HTML components and pages; [go-audit](skills/go-audit/SKILL.md) for security.
- [gomponents](skills/gomponents/SKILL.md) — Build HTML and UI in pure Go with `maragu.dev/gomponents`: reusable `Node` components, `html` elements and attributes, `components` helpers (`HTML5`, `Classes`, `JoinAttrs`), and `http.Adapt`.
  - **Use when:** a Go project already uses gomponents, imports `maragu.dev/gomponents`, or asks for pages, layouts, forms, tables, navbars, footers, lists, or components as Go functions returning `Node`; converting HTML or templates to Go components; or using helpers such as `El`, `Attr`, `Text`, `Raw`, `Map`, `Group`, `If`, `Iff`, `Classes`, `JoinAttrs`, `HTML5`, or `http.Adapt`.
  - **Triggers:** `gomponents`, `Go HTML components`, `Node component`, `maragu.dev/gomponents`, `HTML5 document`, `Go template alternative`, `El`, `Attr`, `Text`, `Raw`, `Map`, `Group`, `If`, `Iff`, `Classes`, `JoinAttrs`, `http.Adapt`.
  - **Route elsewhere:** `html/template` views or general Go HTTP handlers -> [go-web](skills/go-web/SKILL.md); general Go workflow -> [go-dev](skills/go-dev/SKILL.md).
- [templ](skills/templ/SKILL.md) — Build HTML and UI in Go with `github.com/a-h/templ`: `.templ` components, Go expressions and control flow, attributes and sanitization, CSS/script handling, fragments, `templ.Handler`, and testing.
  - **Use when:** a Go project already uses templ, imports `github.com/a-h/templ`, has `*.templ` files, or asks for pages, layouts, forms, tables, navbars, footers, lists, or components in templ syntax; running `templ generate` or `templ fmt`; converting HTML or templates to templ; or using `templ.Component`, `templ.Handler`, `templ.KV`, `templ.Raw`, `templ.JSFuncCall`, `templ.OnceHandle`, `templ.Fragment`, `templ.WithNonce`, or `templ.Flush`.
  - **Triggers:** `templ`, `.templ`, `templ generate`, `templ fmt`, `templ.Component`, `templ.Handler`, `templ.KV`, `templ.Raw`, `templ.JSFuncCall`, `templ.OnceHandle`, `templ.Fragment`, `templ.WithNonce`, `templ.Flush`, `Go HTML components`.
  - **Route elsewhere:** `html/template` views or general Go HTTP handlers -> [go-web](skills/go-web/SKILL.md); general Go workflow -> [go-dev](skills/go-dev/SKILL.md); gomponents views -> [gomponents](skills/gomponents/SKILL.md).
- [go-audit](skills/go-audit/SKILL.md) — Security audit for a Go project. Hunts exploitable flaws and leaves style and general code-quality review alone.
  - **Use when:** asked to security-review or audit a Go repo, service, or CLI; hunt vulnerabilities; run `govulncheck`, `gosec`, or `staticcheck`; check dependency CVEs; review auth, crypto, sessions, or HTTP hardening; trace injection, SSRF, path traversal, secrets, or races; or answer "is this safe to ship" for Go.
  - **Triggers:** `security audit Go`, `Go vulnerability`, `govulncheck`, `gosec`, `staticcheck`, `dependency CVE`, `Go auth`, `Go crypto`, `race`, `secrets`, `SSRF`, `path traversal`, `safe to ship`.
  - **Route elsewhere:** non-Go or whole-project review -> [security-review](skills/security-review/SKILL.md) or [review](skills/review/SKILL.md).

### Frontend UI

- [inert-ui](skills/inert-ui/SKILL.md) — Build server-rendered interactive UI with `inert-ui` (`inertui.dev`): native HTML components driven by `in*` props and callbacks, 40 CSS variables, optional commands, `debug.css`, and framework rules covering React/Next.js, Solid, Astro, Svelte, plain HTML, web components, htmx, and server-driven UI.
  - **Use when:** a project imports `inert-ui/react`, `inert-ui/solid`, `inert-ui/astro`, `inert-ui/svelte`, `inert-ui/shadow`, or `inert-ui/commands`; uses inert-ui components or CSS variables; or asks for dialogs, popovers, menus, selects, tabs, toasts, tables, forms, fields, or HTML-first interactive components without client-side state.
  - **Triggers:** `inert-ui`, `inertui.dev`, `inert-ui/react`, `inert-ui/solid`, `inert-ui/astro`, `inert-ui/svelte`, `inert-ui/shadow`, `inert-ui/commands`, `inTrigger`, `inOpen`, `onInValueChange`, `onInCheckedChange`, `onInOpenChange`, `--in-*`, `40 CSS variables`, `commandfor`, `show-modal`, `debug.css`, `DESIGN.md`, `htmx`.
  - **Route elsewhere:** general Go HTTP apps or templ/gomponents views -> [go-web](skills/go-web/SKILL.md), [templ](skills/templ/SKILL.md), [gomponents](skills/gomponents/SKILL.md).
- [htmx](skills/htmx/SKILL.md) — Build hypermedia-driven web apps with htmx 4: `hx-*` requests, triggers, targeting, swaps, forms, inheritance, OOB swaps and `hx-partial`, boosting, history, headers, streaming HTML, scripting hooks, CSP, and security.
  - **Use when:** a project includes htmx or asks for `hx-*` attributes, partial HTML swaps, progressive enhancement without a JSON API, or htmx config, events, extensions, or migration from htmx 2.
  - **Triggers:** `htmx`, `hx-get`, `hx-post`, `hx-trigger`, `hx-target`, `hx-swap`, `hx-boost`, `hx-partial`, `out-of-band swap`, `HX-Trigger`, `hx-sse`, `hx-ws`, `hx-on`.
  - **Route elsewhere:** Go server-side handlers for htmx fragments -> [go-web](skills/go-web/SKILL.md); non-htmx interactive UI -> [inert-ui](skills/inert-ui/SKILL.md).

### Review and security

- [code-review](skills/code-review/SKILL.md) — Review a diff or proposed code changes for correctness, regressions, test gaps, and maintainability.
  - **Use when:** reviewing changed hunks, a patch, or a commit; before committing a thematic change; before merging a topic branch or pull request.
  - **Triggers:** `code review`, `review this diff`, `review this patch`, `review this commit`, `changed hunks`, `before merge`, `pre-commit review`.
  - **Route elsewhere:** whole-project review -> [review](skills/review/SKILL.md); exploitability tracing -> [security-review](skills/security-review/SKILL.md); Go security scanners -> [go-audit](skills/go-audit/SKILL.md).
- [review](skills/review/SKILL.md) — Whole-project review of a codebase as it stands. Covers correctness, design, security, and hygiene at two depths, plus `understand` and `brief` modes that document what exists and leave issue hunting out.
  - **Use when:** the user says `grok` or `grok the project` for a deep review, `skim` / asks for a quick, light, or fast review, or `understand` / asks what the codebase does or how it works (documentation mode), or `brief` for a short summary; or wants a full-codebase audit rather than a review of a change.
  - **Triggers:** `grok`, `grok the project`, `skim`, `understand`, `explain the codebase`, `brief`, `brief summary`, `quick review`, `light review`, `fast review`, `full-codebase audit`, `review the whole project`.
  - **Route elsewhere:** changed hunks -> [code-review](skills/code-review/SKILL.md); Go security audit with scanners and CVE checks -> [go-audit](skills/go-audit/SKILL.md).
- [security-review](skills/security-review/SKILL.md) — Deep exploitability audit of a codebase, service, infrastructure change, or data flow. Traces attacker-controlled input to its sink, proves reachability, then convicts or kills each candidate.
  - **Use when:** asked to find vulnerabilities, trace injection, SSRF, or traversal, hunt authz bypass, review a trust boundary, or verify a suspected flaw.
  - **Triggers:** `find vulnerabilities`, `exploitability audit`, `attacker-controlled input`, `input to sink`, `trace injection`, `SSRF`, `path traversal`, `authz bypass`, `trust boundary`, `verify this flaw`.
  - **Route elsewhere:** fast pre-launch checklist for an AI-built web app -> [vibe-security](skills/vibe-security/SKILL.md); Go scanners and CVE tracing -> [go-audit](skills/go-audit/SKILL.md).
- [vibe-security](skills/vibe-security/SKILL.md) — Pre-launch checklist for an AI-built ("vibe-coded") web app from Cursor, Lovable, Bolt, v0, Replit, or Claude Code. Fast pass over 54 config-level checks.
  - **Covers:** leaked keys and public env prefixes, RLS and public data APIs, validation and headers, OWASP LLM Top 10, dependency and MCP pinning, and deploy hygiene.
  - **Use when:** asked "is my app safe to ship", "audit this AI-built app", or for a launch-readiness check.
  - **Triggers:** `is my app safe to ship`, `audit this AI-built app`, `vibe-coded app`, `launch-readiness`, `pre-launch`, `leaked keys`, `RLS`, `OWASP LLM Top 10`, `MCP pinning`.
  - **Route elsewhere:** exploit tracing and reachability proof -> [security-review](skills/security-review/SKILL.md); Go-specific checks -> [go-audit](skills/go-audit/SKILL.md).

### Workflow and documentation

- [thematic-git](skills/thematic-git/SKILL.md) — GitLab Flow for branches, environment promotion, releases, and accumulated work. *Thematic* means each commit carries one logical change (a bug fix, a feature, or its directly needed tests/docs), not a bundle of files that happen to sit in the same directory.
  - **Use when:** choosing a branch workflow, preparing a release, promoting between environments, or organizing changes into thematic commits.
  - **Triggers:** `branch workflow`, `GitLab Flow`, `release`, `environment promotion`, `promote to staging`, `promote to production`, `thematic commits`, `split commits`.
- [writing-for-agents](skills/writing-for-agents/SKILL.md) — Write documents an agent reads: skills, `skills/AGENTS.md` / `CLAUDE.md`, or any other agent-facing doc.
  - **Use when:** creating, editing, updating, condensing, or reviewing skills or `skills/AGENTS.md` / `CLAUDE.md`, or when asked to document a repo for agents.
  - **Triggers:** `write a skill`, `update AGENTS.md`, `CLAUDE.md`, `document this repo for agents`, `condense instructions`, `review skill docs`.

### Writing

- [humanize](skills/humanize/SKILL.MD) — Write prose that reads like a person with a point of view wrote it. Skill name: `write-like-a-person`.
  - **Use when:** drafting or rewriting text that should feel authored rather than assembled — essays, newsletters, opinion pieces, personal notes, brand voice work, or drafts that read generic, over-smoothed, or assistant-shaped.
  - **Triggers:** `write this like a human`, `make it sound like me`, `de-slop`, `add voice`, `humanize this`, `sounds like AI`, `consensus-middle prose`.

## Conventions

- Go skills treat [Effective Go](https://go.dev/doc/effective_go) as the baseline for style and structure; call out where modules, generics, or newer stdlib change the answer.
- Skill descriptions stay short: one task, its trigger branches, and the routes to sibling skills.
- To add a skill, create `skills/<name>/SKILL.md` with `name` and `description`, then add one index line to `skills/AGENTS.md`.
- This repo holds documentation only. Check edits by confirming every relative link resolves.
