---
name: debugging
description: "Diagnose and fix unexpected failures, crashes, regressions, flaky tests, or unclear behavior. Use when reproducing an error, tracing a root cause, bisecting changes, reading stack traces or logs, forming hypotheses, or isolating a bug before editing."
license: MIT
---

# Debugging

Reach a reproducible cause before changing code. Optimize for a falsifiable hypothesis and the smallest diagnostic experiment.

## Process

1. Capture the exact failing input, command, environment, expected result, and observed result.
2. Reproduce the failure with the narrowest available test or command.
3. Establish the smallest relevant baseline: the last known good state, passing test, or pristine input.
4. Trace the actual call path from input or trigger to the first failing state.
5. State a hypothesis; identify the observation that would confirm or refute it.
6. Run one cheap, reversible experiment. Avoid broad speculative edits.
7. Fix the root cause, add a focused regression test or equivalent check, and rerun the narrow check plus the relevant suite.
8. If the failure disappears without a proof, keep investigating rather than declaring success.

## Evidence

- Prefer timestamps, logs, stack traces, failing assertions, and minimal reproducers over intuition.
- Separate observations from hypotheses.
- Preserve unrelated work; do not discard diagnostics or user changes.
- Treat flaky failures as nondeterministic behavior: record frequency, environment, timing, and shared state before editing.

## Completion

Report the reproducer, root cause, fix, regression coverage, and checks run. State unresolved uncertainty explicitly.
