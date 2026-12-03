# Agent skills collection

Index of skills in this directory. Each skill is a `SKILL.md` under `<name>/`; its frontmatter `description` controls model invocation.

## Skills

- [`go-dev`](go-dev/SKILL.md) — Go projects: module layout, idioms, commands, testing, profiling, and concurrency.
- [`go-web`](go-web/SKILL.md) — Go HTTP applications: handlers, templates, assets, SSE, WebSockets, sessions, databases, and integration tests.
- [`go-audit`](go-audit/SKILL.md) — Go vulnerability audit: reachable flaws, scanners, dependency risk, and security triage.
- [`code-review`](code-review/SKILL.md) — Review a diff or commit for regressions, correctness, tests, design, and changed-code security.
- [`security-review`](security-review/SKILL.md) — Language-neutral vulnerability review across web, infrastructure, dependencies, and trust boundaries.
- [`review`](review/SKILL.md) — Whole-project review: use `grok` for deep analysis or `skim` for a quick pass.
- [`thematic-git`](thematic-git/SKILL.md) — GitLab Flow, releases, branch promotion, and thematic commits.
- [`writing-for-agents`](writing-for-agents/SKILL.md) — Write concise skills and AGENTS.md/CLAUDE.md documents for reliable agent consumption.

## Conventions

- Keep skill descriptions as short context pointers: one task, its trigger branches, and cross-skill routes.
- New skills: add `<name>/SKILL.md` with `name` and `description`, then add a single index entry here.
- Documentation-only repo; validate edits by checking relative links and confirming their targets exist.