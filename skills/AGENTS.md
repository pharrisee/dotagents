# Agent skills collection

Index of skills in this directory. Each skill is a `SKILL.md` (or `SKILL.MD`) under `<name>/`; its frontmatter `description` controls model invocation.

## Skills

- [`go-dev`](go-dev/SKILL.md) — Go projects: module layout, idioms, commands, testing, profiling, and concurrency.
- [`go-web`](go-web/SKILL.md) — Go HTTP applications: handlers, templates, assets, SSE, WebSockets, sessions, databases, and integration tests; routes templ and gomponents views to their skills.
- [`gomponents`](gomponents/SKILL.md) — Go HTML components: `Node` composition, `html`/`components`/`http` packages, escaping, and testing.
- [`templ`](templ/SKILL.md) — Go HTML components with templ: `.templ` syntax, generate/fmt, attributes, CSS/scripts, fragments, HTTP handlers, and testing.
- [`inert-ui`](inert-ui/SKILL.md) — Server-rendered interactive UI with inert-ui: native components, `in*` props/callbacks, CSS variables, commands, debug.css, and framework rules.
- [`htmx`](htmx/SKILL.md) — Hypermedia-driven web apps with htmx 4: `hx-*` requests/triggers/targets/swaps, forms, inheritance, OOB swaps and partials, boosting, history, headers, streaming, scripting, and CSP.
- [`go-audit`](go-audit/SKILL.md) — Go vulnerability audit: reachable flaws, scanners, dependency risk, and security triage.
- [`code-review`](code-review/SKILL.md) — Review a diff or commit for regressions, correctness, tests, design, and changed-code security.
- [`security-review`](security-review/SKILL.md) — Language-neutral vulnerability review across web, infrastructure, dependencies, and trust boundaries.
- [`vibe-security`](vibe-security/SKILL.md) — Pre-launch security pass on an AI-built app: keys, authz/IDOR, RLS, input/output, OWASP LLM Top 10, supply chain, deploy.
- [`review`](review/SKILL.md) — Whole-project review: use `grok` for deep analysis, `skim` for a quick pass, `understand` to document what exists without hunting issues, or `brief` for a short summary.
- [`thematic-git`](thematic-git/SKILL.md) — GitLab Flow, releases, branch promotion, and thematic commits.
- [`writing-for-agents`](writing-for-agents/SKILL.md) — Write concise skills and AGENTS.md/CLAUDE.md documents for reliable agent consumption.
- [`humanize`](humanize/SKILL.MD) — Write prose with an authored voice: de-slopping, voice rewrites, and avoiding assistant-shaped text (skill name `write-like-a-person`).

## Conventions

- Go skills use [Effective Go](https://go.dev/doc/effective_go) as the baseline for language-level style and structure; note where modules, generics, or newer stdlib supersede it.
- Keep skill descriptions as short context pointers: one task, its trigger branches, and cross-skill routes.
- New skills: add `<name>/SKILL.md` with `name` and `description`, then add a single index entry here.
- Documentation-only repo; validate edits by checking relative links and confirming their targets exist.