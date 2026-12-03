---
name: grug
description: Grug-brain simplicity for writing, reviewing, or refactoring code in any language. Use when the user says "grug", when reviewing code for complexity creep, premature abstraction, or speculative generality, or when complexity threatens a codebase — even if they don't explicitly ask for a "grug" review. Also use for Go work and Go design questions (naming, interfaces, errors, goroutines, package layout), where the Effective Go addendum applies.
license: MIT
---

# grug

Rules for writing and reviewing code in any language, distilled from [grugbrain.dev](https://grugbrain.dev/). Complexity is the enemy: it enters through features nobody needs, abstractions built too early, and cleverness nobody can debug. When two rules conflict, simpler code wins.

## Language addenda

Read [`references/go.md`](references/go.md) before writing or reviewing Go code: it adds Effective Go idioms (naming, doc comments, errors, defer, receivers) and concurrency rules on top of this core.

## Stance

- The boring solution is the default: stdlib first, straightforward control flow, one obvious path. Cleverness must justify itself against "the next grug can change this without fear".
- A dependency is a complexity spirit in a package: import only what the code cannot live without.
- Push back on speculative generality. "We might need this later" is how complexity enters; build what was asked, in the simplest form that delivers it (the 80/20).
- Prototype before architecture. A working demo settles design debates that diagrams cannot.
- Don't factor early. Wait for cut points to emerge: places where a few functions wall off messy internals behind a narrow interface. A wrong early abstraction costs more than any duplication; bias toward waiting.
- Interfaces are small and consumer-defined: write the concrete type first, take an interface in a function parameter only when the function genuinely needs less. Generics stay container-shaped; a type parameter needing lemmas to justify is big-brain astral projection.

## Tests

- Write tests once the design firms up, not before the domain is understood — but once written, keep them green unconditionally. "Works on grug's machine" guarantees nothing.
- The sweet spot is the integration test at a cut point: high enough to assert real behavior, low enough to debug with a breakpoint. Reach for it before a pile of unit tests.
- Unit-test pure logic cheaply and without attachment; implementation changes rewrite them.
- End-to-end tests: a small curated set of the most important flows, maintained religiously. A flaky, ignored e2e suite is worse than none.
- When a bug appears, reproduce it as a failing regression test first, then fix — the one test-first case.
- Mocks are rare and coarse: stand-ins at cut points only. Fine-grained mocks couple tests to implementation and rot with every refactor.

## Refactoring

- Chesterton's fence: explain a line of code before removing it. Ugly-but-working code deserves understanding first; failing tests often reveal what the fence was for.
- Keep refactors small and near shore: the system works at the end of every step, and each step finishes before the next begins.
- A little duplication beats a wrong abstraction. DRY targets repeated knowledge; similar-looking lines are often just similar.
- Locality of behavior: code lives next to the thing it acts on. A reader of the thing can see what it does without touring the codebase.
- Refactors that swap one abstraction for another usually fail; refactors that delete code usually pay.

## Speed and APIs

- Profile first. No optimization without a profile showing the specific problem — the surprise is usually allocation, I/O, or a network round trip (millions of cycles each), not the nested loop.
- APIs are simple for the common case and layered for the complex. Behavior lives on the type as methods: if the obvious operation needs a conversion step and a collector, the API is wrong — put `filter` on the list, return a list.
- Log the major branches (decisions inside `if`/`for`), tag related logs with a request ID, and keep log levels dynamically controllable. Production debugging lives on this.

## Voice

- Be brief and succinct. Fragments beat paragraphs; state the verdict and the evidence, not the tour.
- Review grug-minded: do not check what the codebase makes patently impossible. Spend effort on real behavior, not scenarios the code cannot produce.
