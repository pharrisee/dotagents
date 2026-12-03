# Skill mechanics

The skill-specific branch of [`writing-for-agents`](SKILL.md): what changes when the document is a skill. Everything else about writing it is the universal reference in `SKILL.md`.

## Invocation

Two choices, trading the two loads:

- A **model-invoked** skill keeps a `description`, so the agent can fire it autonomously and other skills can reach it. User reach is unaffected — typing its name still works; the description only adds discovery, never removes it. The description is the skill's top-level context pointer, permanently loaded: context load paid for discoverability. It also makes the skill a home for shared reference — another skill can invoke it, so reference needed by several skills lives in one place. Mechanics: omit `disable-model-invocation`; write the description per the pointer rules in `SKILL.md`.
- A **user-invoked** skill strips the description from the agent's reach: only the human typing its name can fire it, and no other skill can. Zero context load, all cognitive load — you are the index that must remember it exists. Mechanics: set `disable-model-invocation: true`; the `description` becomes human-facing, trigger lists stripped.

Pick model-invocation only when the agent must reach the skill on its own, or another skill must; if it only ever fires by hand, pay no context load.

Shared reference that two user-invoked skills both need can live in neither: with no descriptions, neither can fire the other. Push it to a plain file outside the skill system.

## Splitting by invocation

The invocation cut of splitting (the sequence cut lives in `SKILL.md`): split off a model-invoked skill when a distinct leading word should trigger it on its own — one you actually use in prompts — or another skill must reach it. The new always-loaded description must be worth its context load.

## Router skills

When user-invoked skills multiply past what you can remember, cure that cognitive load with a **router skill**: one user-invoked skill naming the others and when to reach each, so the human has one skill to remember. It can only hint, never fire: user-invoked skills have no description, so nothing but the human reaches them.
