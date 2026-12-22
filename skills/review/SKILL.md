---
name: review
description: "Whole-project review of a codebase as it stands — not a diff — to review at two depths (correctness, design, security, hygiene) or to explain what exists without hunting issues. Use when the user says \"grok\" or \"grok the project\" (deep), says \"skim\" or asks for a quick/light/fast review (quick), says \"understand\" or asks what the codebase does or how it works (documentation mode), says \"brief\" (short documentation summary), or wants a full-codebase audit rather than a review of a change. For changed hunks, use code-review; for a Go-specific security audit with scanners and CVE checks, use go-audit."
license: MIT
---

Whole-project review. Scope is the codebase as it stands, not a diff: no git ranges, no changed-file filters. Single agent throughout — no sub-agents. The trigger word picks the mode: **grok** → deep, **skim** (or a quick/light/fast review) → quick, **understand** → document what exists, **brief** → short version of understand.

Shared evidence bar for quick and deep modes: record every finding as *file:symbol* → what's wrong → why it matters → suggested fix, verified by tracing the actual call paths — never from plausibility alone.

## Understand mode

Explain the codebase as it stands; do not hunt for issues, rank findings, or suggest changes unless asked.

Read, in this order:

1. **README + dependency manifest**: stated purpose, dependencies, how it is built and run.
2. **Skeleton**: entrypoint(s), module layout, build/run config.
3. **Spine**: the path a request/input takes end to end, traced through the real files.
4. **Surface**: what the project exposes — HTTP routes, CLI flags, exported APIs, embedded assets.
5. **Docs and tests**: stated intent, contracts, and what the tests actually pin down.

Output a structured walkthrough: what the project does, entrypoints, the spine (named files and functions), the exposed surface, main components and their responsibilities, external dependencies, and where the main contracts live. Cite `file:symbol` for each claim. Note gaps or stale docs only as description, not as findings. Completion criterion: a reader could navigate the repo and know where each behavior lives without opening it cold.

## Brief mode

A short version of understand mode. Explain what the codebase is and how it works; do not hunt for issues, rank findings, or suggest changes.

Skim the README, dependency manifest, entrypoints, and main spine. Output at most one short paragraph or five bullets covering: what the project does, its entrypoints, the main data flow, and its exposed surface. Cite `file:symbol` for key claims. Stop as soon as the reader can orient themselves in the repo.

## Quick mode

### Map

Read, in this order, and stop as soon as you can state what the project does and where its main data flow lives:

1. **README + dependency manifest**: what it is, what it leans on.
2. **Entrypoints + module layout**: one directory listing deep; read only entrypoint files.
3. **Spine**: the main request/input path end to end, traced through the real files — this is where review effort goes.

Completion criterion: you can state in one paragraph what the project does, its main data flow, and its exposed surface, with file references.

### Sweep

One combined pass over the code, in priority order:

1. **Spine**: bugs, broken error handling, unhandled edge cases, races, resource leaks — verify by tracing the real call path.
2. **Surface**: HTTP routes, CLI flags, exported APIs — auth gaps, injection, exec of untrusted input, secrets in code. Reachable paths only.
3. **Spot-check the rest**: grep-driven, not exhaustive — TODO/FIXME, panics, swallowed errors, duplicated logic that has drifted, dead exports, contradicting docs.
4. **Structure**: at most the one design smell that jumps out. Do not go looking for architecture to critique.

### Report

A single ranked list, worst first, capped at 10 findings, each tagged with its dominant axis — `[correctness]`, `[security]`, `[design]`, `[hygiene]` — no sections, no cross-axis duplication. End with one line naming the thing that most needs fixing, or "nothing significant". If the sweep turns up something bigger than a quick pass can settle — wide races, systemic rot, an unclear spine — say so and recommend deep mode.

## Deep mode

### Phase 1: Grok — build the mental model

Read, in this order:

1. **Skeleton**: entrypoint(s), module layout, dependency manifest (`go.mod`, `package.json`, …), build/run config.
2. **Spine**: the path a request/input takes end to end through the code. Trace it by reading the real files, not names.
3. **Surface**: what the project exposes — HTTP routes, CLI flags, exported APIs, embedded assets.
4. **Docs**: any README, standards, ADRs, comments claiming intent.

Write the model down — entrypoints, the spine (named files and functions), the surface, stated intent. This is the review map: every sweep in Phase 2 walks it, then ranges beyond it. Completion criterion: you can state what the project does, its main data flow, and its declared contracts in a paragraph, with file references.

### Phase 2: Review — four sweeps

Use a grug-minded baseline across the sweeps: complexity is the dominant design risk. Prefer the implementation that is easiest to understand and change; reject speculative abstraction, premature splitting, and cleverness that no stable cut point justifies. Understand working fences before recommending removal. Judge duplicated or separated code by locality of behavior and actual maintenance cost, not by style alone.

Strictly sequential — finish one axis before starting the next. Each sweep starts from the spine and surface mapped in Phase 1, then extends over the rest of the tree. Cap each axis at 400 words, findings ranked worst-first.

- **Correctness**: bugs, broken error handling, unhandled edge cases, races, resource leaks, off-by-one, contract mismatches between callers and callees.
- **Design**: module boundaries, coupling, dead abstractions, and the Fowler smell baseline — Mysterious Name, Duplicated Code, Feature Envy, Data Clumps, Primitive Obsession, Repeated Switches, Shotgun Surgery, Divergent Change, Speculative Generality, Message Chains, Middle Man, Refused Bequest — judged as labelled heuristics, never hard violations; documented repo intent overrides the baseline. Judge the architecture that exists, not the one you'd build.
- **Security**: injection, exec of untrusted input, missing auth on exposed surface, secrets in code, unsafe deserialization, dependency risk. Evidence-backed only: cite the file and the reachable path from the surface to the flaw; no theoretical findings.
- **Hygiene**: dead code, unused exports, stubs and no-ops left behind, contradicting docs, drift between duplicated logic, tooling-ignorable warnings that signal rot. Only what a maintainer would want deleted or reconciled.

### Report

Four sections — `## Correctness`, `## Design`, `## Security`, `## Hygiene` — as recorded during the sweeps. Do not merge, rerank, or deduplicate across axes: a finding may legitimately appear in two, and the duplication is information (it means the same flaw bites twice). End with a one-line summary per axis: finding count + the single worst issue. Then one line overall naming the thing that most needs fixing, chosen only when one finding dominates all axes — otherwise say the axes are independent.
