---
name: writing-for-agents
description: Writing documents for agents — skills, AGENTS.md / CLAUDE.md, or any doc an agent consumes. Use when creating, editing, updating, condensing, or reviewing skills or AGENTS.md/CLAUDE.md, or when asked to document a repo for agents.
license: MIT
---

Reference for writing any document an agent consumes: a skill, an `AGENTS.md` / `CLAUDE.md`, or a doc reached by a pointer. The packaging differs; the writing does not — the same levers make each run predictable, since the agent takes the same _process_ every run. When the document is a skill, read [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md) for frontmatter, invocation choice, and router skills.

## Grug mindset

- Complexity is the enemy of maintainable agent instructions. Keep the always-loaded file short and put uncommon branches behind clear pointers.
- Prototype with a real prompt before designing elaborate structure. Add abstractions only after a stable cut point appears.
- Keep behavior near the document or skill that invokes it. Remove repetition, preserve working fences, and prefer a few concrete rules over a general essay.

## Recipe: writing an AGENTS.md

An AGENTS.md is loaded into every agent session in the repo, so every line costs tokens on every task. Treat it like a hot code path: short, factual, no filler, target ≤ 60 lines. If a line would not prevent an agent mistake or save an agent a search, cut it.

1. **Recon** — derive everything from the repo; never invent. Read, in this order: existing instructions (current AGENTS.md, README.md, CONTRIBUTING.md — reuse what is true, link what is long); task runners and manifests (Makefile, Taskfile.yml, justfile, package.json scripts, pyproject.toml, go.mod, Cargo.toml) — where the real commands live; CI (.github/workflows or equivalent) — ground truth for the canonical build/test/lint commands and their required env; root config (linters, formatters, Dockerfile, generated-code markers). Completion criterion: you can state what the project is, its canonical build/test/lint commands, and its one or two structural gotchas, with file references.
2. **Verify** — run every command you are about to document (build and test at minimum; skip anything destructive or slow). Document the exact invocation that works, including env vars and prerequisites. An unverified command in an AGENTS.md is a bug.
3. **Draft** — sections, in this order: one-line overview (what this project is; not a paragraph); commands (build, test including single-test/package invocation, lint/format, run — exact, copy-pasteable, verified; note the task runner); gotchas (codegen required before build, generated directories — do not edit, required env/ports, where tests live, domain quirks); conventions, only what differs from the language default, each pointing at one exemplar file or symbol rather than explained at length.

Every line must pass the one-line test: *would an agent plausibly get this wrong, or waste a search, without it?* Never include generic advice ("write clean code", "add tests") — agents ignore it, correctly; anything discoverable in seconds (dependency lists, standard conventions, directory trees); duplication of the README — link to it; history, roadmap, or rationale essays.

**Updating an existing AGENTS.md**: cut more than you add. Verify every existing command still works; delete sections that fail the one-line test; merge overlapping sections. Report what you cut and why, one sentence each.

## Context pointers

A **context pointer** is a reference held in context that names out-of-context material and encodes the condition for reaching it — a skill's description, or an `AGENTS.md` line naming a doc. Its _wording_, not its target, decides when and how reliably the agent reaches the material; a must-have target behind weak wording is a variance bug. Sharpen the wording first; inline the material only if sharpening fails.

A pointer states what the material is and lists the **branches** that trigger reaching it (a branch is a distinct case the document handles). Being always-loaded, it earns harder pruning than the body:

- **Front-load the leading word** — the pointer is where triggering happens.
- **One trigger per branch**: synonyms renaming one branch are one branch written twice.
- **Cut identity the body already carries.**

## The two loads

- **Context load** is the cost of always-loaded material — an `AGENTS.md` line, a skill description — paid every turn whether or not it fires.
- **Cognitive load** is the cost on the human of knowing which documents exist and when to reach for each. The human is the index; this is the price of human agency, not a cost to minimise.

Material behind a pointer escapes context load for the pointer's own line; material with no pointer rides entirely on cognitive load.

## Information hierarchy

A document is built from two content types: **steps** (ordered actions) and **reference** (rules and facts consulted on demand), mixed freely. Rank each piece by how immediately the agent needs it:

1. **In-file step** — the primary tier: what the agent does, in order.
2. **In-file reference** — consulted on demand. A flat peer-set (every rule of a review on one rung) is a fine arrangement, not a smell.
3. **Disclosed reference** — pushed out behind a context pointer, loaded only when it fires.

Push too little down and the top bloats; push too much and you hide material the agent needs. That tension is the whole decision.

**Progressive disclosure** is the move down the ladder so the top stays legible — a hierarchy lever, not a token optimisation. Branching is the disclosure test: inline what every branch needs, disclose what only some branches reach. When steps exist, reference that belongs behind a pointer buries them and turns attending to them into a coin-flip.

**Co-location** is the within-file companion: keep a concept's definition, rules, and caveats under one heading, so reading one part brings its neighbours. The test: the document reads like documentation written for the agent. (Distinct from duplication, which repeats one meaning in two places.)

**Sprawl** is the failure mode: a document too long even when every line is live. Attention thins across the excess; the cure is the ladder — disclose reference, split by branch or sequence.

## Steps and completion criteria

Every step ends on a **completion criterion**, the condition that tells the agent the work is done:

- **Clarity** guards against **premature completion** — ending the step before it is genuinely done, attention slipping to _being done_. The visible post-completion steps supply the pull; the criterion's clarity is the resistance. Defend in order: sharpen the bound first (local and cheap); only if it is irreducibly fuzzy _and_ you observe the rush, hide the later steps — which works only across a real context boundary (a hand-off or subagent dispatch; an inline call leaves them in context and clears nothing).
- **Demand** drives **legwork**: "every modified model accounted for" forces thorough work where "produce a change list" does not. Demand binds flat reference just as "every step done" binds a sequence — an all-reference document still carries an exhaustiveness bar.

The strongest criteria are both checkable and exhaustive.

## When to split

Splitting spends one of the two loads, so the cut must earn it:

- **By sequence**: split a run of steps whose later steps tempt the agent to rush the one in front; keeping them out of view drives legwork. (Merging exposes each step to what follows — the reverse failure.)
- **By invocation**: see [`SKILL-MECHANICS.md`](SKILL-MECHANICS.md).

## Leading words

A **leading word** is a compact concept already living in the model's pretraining that the agent thinks with while running the document (_lesson_, _fog of war_, _tracer bullets_) — repeated as a token, never as a sentence. Recruited priors let it anchor a region of behaviour in the fewest tokens. It anchors twice: in the body, _execution_ — the same behaviour each appearance, and inside flat reference attention on a class of thing to look for; in a pointer, _invocation_ — shared language across prompts, docs, and codebase makes the material reliably reachable. Prefer a pretrained word: a coined one recruits no priors, paying in definition tokens what the existing word gives free.

Refactor with it: a triad spelled out at three sites, a pointer gesturing a sentence — each collapses to a token. "Fast, deterministic, low-overhead" → _tight_ (a _tight_ loop); "a loop you believe in" → _red_, a fuzzy gate become binary state.

**Negation** is the failure mode beside this lever: steering by prohibition drags the forbidden behaviour into context and makes it more available, so the ban half-reads as an instruction to do it. Prompt the **positive** — state the target behaviour so the banned one is never spoken. A prohibition earns its place only as a hard guardrail that cannot be phrased positively, and even then pair it with the positive target.

## Pruning

- Keep each meaning in a **single source of truth**: one authoritative place, so changing the behaviour is a one-place edit. **Duplication** costs maintenance and tokens, and inflates a meaning's prominence past its rank. (The inverse of a leading word, which repeats a token on purpose, never the meaning.)
- The **environment** is a source of truth too (`package.json` scripts, `--help` output, directory layout): a document restating it is a **cache**. Cache only what the agent cannot find by looking — the unwritten convention, the reason behind a choice, the gotcha no config confesses.
- Check every line for **relevance**: a line loses it by never bearing on the task, or by going stale. Without this discipline the fate is **sediment** — stale layers settling because adding feels safe and removing feels risky.
- Hunt **no-ops** sentence by sentence: an instruction the model already obeys by default pays load to say nothing. The test is model-relative — settle disagreement by running the document, not by debate. A failed sentence is deleted whole; a too-weak leading word (_be thorough_) gets a stronger one (_relentless_), not a different technique.
