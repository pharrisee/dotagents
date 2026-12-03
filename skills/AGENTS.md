# Agent skills collection

Index of skills in this directory. Each skill is a `SKILL.md` under `<name>/`; trigger words live in its frontmatter `description`.

## Skills

- `go-audit` — security audit of a Go project; scanners, manual flaw classes, triage, report.
- `go-dev` — Go development workflow: layout, commands, testing, token-efficient habits.
- `bubbletea` — terminal UIs with Bubble Tea; templates, layout, keymaps, state, and modes.
- `grug` — grug-brain simplicity; fires on "grug" or complexity creep. Go addendum in `grug/references/go.md`.
- `review` — whole-project review; "grok" = deep, "skim" = quick.
- `thematic-git` — apply GitLab Flow to branches, promotion, releases, and thematic commits.
- `writing-for-agents` — writing docs agents consume (skills, AGENTS.md). Mechanics in `writing-for-agents/SKILL-MECHANICS.md`.
- `find-mcps` — discover and configure MCP servers from the official registry.
- `find-skills` — discover and install agent skills.

## Conventions

- All skills are model-invoked (descriptions loaded every session); keep descriptions tight.
- New skills: add `<name>/SKILL.md` with `name` and `description` frontmatter, then update this index.
- Documentation-only repo; validate edits by checking relative links and confirming their targets exist.