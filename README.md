# Agent Skills

Collection of agent skills for coding, UI, review, Go development, security, and writing tasks. Skill directories live under `skills/`, each containing its instructions in `SKILL.md` (except `skills/humanize/SKILL.MD`), with frontmatter `name` and `description`. The description is the selection surface: it names the task, its trigger words, and routes to sibling skills.

## Quick routing

| Goal | Triggers | Start with |
| --- | --- | --- |
| Review a diff, patch, commit, or proposed change | `code review`, `review this diff`, `review this patch`, `review this commit`, `changed hunks`, `before merge` | [code-review](skills/code-review/SKILL.md) |
| Review, understand, or summarize a whole codebase | `grok`, `skim`, `quick review`, `full-codebase audit`, `understand`, `explain the codebase`, `brief`, `brief summary` | [review](skills/review/SKILL.md) |
| Find exploitable flaws and prove reachability | `find vulnerabilities`, `trace injection`, `SSRF`, `path traversal`, `authz bypass`, `trust boundary` | [security-review](skills/security-review/SKILL.md) |
| Check an AI-built web app before launch | `is my app safe to ship`, `audit this AI-built app`, `vibe-coded` | [vibe-security](skills/vibe-security/SKILL.md) |
| Audit Go code, tools, dependencies, or CVEs | `security audit`, `govulncheck`, `gosec`, `staticcheck`, `CVE` | [go-audit](skills/go-audit/SKILL.md) |
| Develop or maintain a Go project | `Go project`, `Go module`, `Go tests`, `Go formatting` | [go-dev](skills/go-dev/SKILL.md) |
| Build HTML components or pages in Go with gomponents | `gomponents`, `maragu.dev/gomponents` | [gomponents](skills/gomponents/SKILL.md) |
| Build HTML components or pages in Go with templ | `templ`, `github.com/a-h/templ`, `*.templ` | [templ](skills/templ/SKILL.md) |
| Build a Go HTTP/web application | `net/http`, `HTTP handlers`, `routing`, `middleware`, `SSE`, `WebSocket` | [go-web](skills/go-web/SKILL.md) |
| Build server-rendered interactive UI with inert-ui | `inert-ui`, `inertui.dev`, `dialogs`, `popovers`, `menus`, `toasts` | [inert-ui](skills/inert-ui/SKILL.md) |
| Choose a branch, release, or commit workflow | `branch workflow`, `release`, `thematic commits`, `GitLab Flow` | [thematic-git](skills/thematic-git/SKILL.md) |
| Write docs or instructions for agents | `write a skill`, `update AGENTS.md`, `CLAUDE.md`, `condense instructions` | [writing-for-agents](skills/writing-for-agents/SKILL.md) |
| Rewrite prose in a human voice | `write this like a human`, `make it sound like me`, `de-slop`, `add voice` | [humanize](skills/humanize/SKILL.MD) |

## Skills

### Go

- [go-dev](skills/go-dev/SKILL.md) — Go development workflow and token-efficient agent habits: project and module layout, idioms, commands, diagnostics, generics, concurrency, testing, and profiling.
  - **Use when:** working in a Go codebase — building, testing, navigating modules, formatting, naming, handling errors, profiling, or reviewing goroutines.
  - **Triggers:** `Go project`, `module layout`, `go test`, `go build`, `idiomatic Go`, `generics`, `goroutine`, `concurrency`, `profiling`.
  - **Pairs with:** [go-web](skills/go-web/SKILL.md) for HTTP services; [go-audit](skills/go-audit/SKILL.md) for security review.
- [go-web](skills/go-web/SKILL.md) — Build and maintain Go web applications with `net/http`, HTML templates, static CSS and JavaScript assets, Server-Sent Events, WebSockets, middleware, sessions, databases, and browser/server integration.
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
- [go-audit](skills/go-audit/SKILL.md) — Security audit of a Go project that finds exploitable flaws, not style or general code-quality issues.
  - **Use when:** asked to security-review or audit a Go repo, service, or CLI; hunt vulnerabilities; run `govulncheck`, `gosec`, or `staticcheck`; check dependency CVEs; review auth, crypto, sessions, or HTTP hardening; trace injection, SSRF, path traversal, secrets, or races; or answer "is this safe to ship" for Go.
  - **Triggers:** `security audit Go`, `Go vulnerability`, `govulncheck`, `gosec`, `staticcheck`, `dependency CVE`, `Go auth`, `Go crypto`, `race`, `secrets`, `SSRF`, `path traversal`, `safe to ship`.
  - **Route elsewhere:** non-Go or whole-project review -> [security-review](skills/security-review/SKILL.md) or [review](skills/review/SKILL.md).

### Frontend UI

- [inert-ui](skills/inert-ui/SKILL.md) — Build server-rendered interactive UI with `inert-ui` (`inertui.dev`): native HTML components with `in*` props and callbacks, 40 CSS variables, optional commands, `debug.css`, and framework rules for React/Next.js, Solid, Astro, Svelte, plain HTML, web components, htmx, and server-driven UI.
  - **Use when:** a project imports `inert-ui/react`, `inert-ui/solid`, `inert-ui/astro`, `inert-ui/svelte`, `inert-ui/shadow`, or `inert-ui/commands`; uses inert-ui components or CSS variables; or asks for dialogs, popovers, menus, selects, tabs, toasts, tables, forms, fields, or HTML-first interactive components without client-side state.
  - **Triggers:** `inert-ui`, `inertui.dev`, `inert-ui/react`, `inert-ui/solid`, `inert-ui/astro`, `inert-ui/svelte`, `inert-ui/shadow`, `inert-ui/commands`, `inTrigger`, `inOpen`, `onInValueChange`, `onInCheckedChange`, `onInOpenChange`, `--in-*`, `40 CSS variables`, `commandfor`, `show-modal`, `debug.css`, `DESIGN.md`, `htmx`.
  - **Route elsewhere:** general Go HTTP apps or templ/gomponents views -> [go-web](skills/go-web/SKILL.md), [templ](skills/templ/SKILL.md), [gomponents](skills/gomponents/SKILL.md).

### Review and security

- [code-review](skills/code-review/SKILL.md) — Review a diff or proposed code changes for correctness, regressions, test gaps, and maintainability.
  - **Use when:** reviewing changed hunks, a patch, or a commit; before committing a thematic change; before merging a topic branch or pull request.
  - **Triggers:** `code review`, `review this diff`, `review this patch`, `review this commit`, `changed hunks`, `before merge`, `pre-commit review`.
  - **Route elsewhere:** whole-project review -> [review](skills/review/SKILL.md); exploitability tracing -> [security-review](skills/security-review/SKILL.md); Go security scanners -> [go-audit](skills/go-audit/SKILL.md).
- [review](skills/review/SKILL.md) — Whole-project review of a codebase as it stands — not a diff — covering correctness, design, security, and hygiene at two depths, plus understand and brief modes that document what exists without hunting issues.
  - **Use when:** the user says `grok` or `grok the project` for a deep review, `skim` / asks for a quick, light, or fast review, or `understand` / asks what the codebase does or how it works (documentation mode), or `brief` for a short summary; or wants a full-codebase audit rather than a review of a change.
  - **Triggers:** `grok`, `grok the project`, `skim`, `understand`, `explain the codebase`, `brief`, `brief summary`, `quick review`, `light review`, `fast review`, `full-codebase audit`, `review the whole project`.
  - **Route elsewhere:** changed hunks -> [code-review](skills/code-review/SKILL.md); Go security audit with scanners and CVE checks -> [go-audit](skills/go-audit/SKILL.md).
- [security-review](skills/security-review/SKILL.md) — Deep exploitability audit of a codebase, service, infrastructure change, or data flow: trace attacker-controlled input to a sink, prove reachability, and convict or kill each candidate.
  - **Use when:** asked to find vulnerabilities, trace injection, SSRF, or traversal, hunt authz bypass, review a trust boundary, or verify a suspected flaw.
  - **Triggers:** `find vulnerabilities`, `exploitability audit`, `attacker-controlled input`, `input to sink`, `trace injection`, `SSRF`, `path traversal`, `authz bypass`, `trust boundary`, `verify this flaw`.
  - **Route elsewhere:** fast pre-launch checklist for an AI-built web app -> [vibe-security](skills/vibe-security/SKILL.md); Go scanners and CVE tracing -> [go-audit](skills/go-audit/SKILL.md).
- [vibe-security](skills/vibe-security/SKILL.md) — Pre-launch checklist for an AI-built ("vibe-coded") web app from Cursor, Lovable, Bolt, v0, Replit, or Claude Code. Fast pass over 54 config-level checks.
  - **Covers:** leaked keys and public env prefixes, RLS and public data APIs, validation and headers, OWASP LLM Top 10, dependency and MCP pinning, and deploy hygiene.
  - **Use when:** asked "is my app safe to ship", "audit this AI-built app", or for a launch-readiness check.
  - **Triggers:** `is my app safe to ship`, `audit this AI-built app`, `vibe-coded app`, `launch-readiness`, `pre-launch`, `leaked keys`, `RLS`, `OWASP LLM Top 10`, `MCP pinning`.
  - **Route elsewhere:** exploit tracing and reachability proof -> [security-review](skills/security-review/SKILL.md); Go-specific checks -> [go-audit](skills/go-audit/SKILL.md).

### Workflow and documentation

- [thematic-git](skills/thematic-git/SKILL.md) — Apply GitLab Flow to project branches, environment promotion, releases, and accumulated work.
  - **Use when:** choosing a branch workflow, preparing a release, promoting between environments, or organizing changes into thematic commits.
  - **Triggers:** `branch workflow`, `GitLab Flow`, `release`, `environment promotion`, `promote to staging`, `promote to production`, `thematic commits`, `split commits`.
- [writing-for-agents](skills/writing-for-agents/SKILL.md) — Write documents for agents: skills, `skills/AGENTS.md` / `CLAUDE.md`, or any doc an agent consumes.
  - **Use when:** creating, editing, updating, condensing, or reviewing skills or `skills/AGENTS.md` / `CLAUDE.md`, or when asked to document a repo for agents.
  - **Triggers:** `write a skill`, `update AGENTS.md`, `CLAUDE.md`, `document this repo for agents`, `condense instructions`, `review skill docs`.

### Writing

- [humanize](skills/humanize/SKILL.MD) — Write prose that reads as though a person with a point of view wrote it, not as though a machine is performing "human." Skill name: `write-like-a-person`.
  - **Use when:** drafting or rewriting text that should feel authored rather than assembled — essays, newsletters, opinion pieces, personal notes, brand voice work, or drafts that read generic, over-smoothed, or assistant-shaped.
  - **Triggers:** `write this like a human`, `make it sound like me`, `de-slop`, `add voice`, `humanize this`, `sounds like AI`, `consensus-middle prose`.

## Conventions

- Go skills use [Effective Go](https://go.dev/doc/effective_go) as the baseline for language-level style and structure.
- Keep skill descriptions as short context pointers: one task, its trigger branches, and cross-skill routes.
- New skills: add `skills/<name>/SKILL.md` with `name` and `description`, then add an index entry to `skills/AGENTS.md`.
- This is a documentation-only repository. Validate edits by checking relative links and confirming their targets exist.
