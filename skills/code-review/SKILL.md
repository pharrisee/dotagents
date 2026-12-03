---
name: code-review
description: "Review a diff or proposed code changes for correctness, regressions, test gaps, and maintainability. Use after implementation, before merge, or when asked to review changed hunks, a pull request, a patch, or a commit. For a whole-project review as it stands, use review."
license: MIT
---

# Code review

Review only the requested change; preserve the repository's existing contracts and conventions.

## Grug mindset

- Complexity is the dominant review risk. Reject abstractions that solve only hypothetical futures or make stable behavior harder to trace.
- Prefer the smallest change that delivers the requested behavior. Call out unnecessary frameworks, indirection, mock layers, and premature factoring.
- Preserve working fences until their purpose is established. Recommend a small, reversible refactor when the current shape blocks the change.
- Failing behavior should get a focused regression test first; implementation-pure unit tests and mock-heavy tests do not compensate for missing integration coverage.

## Scope

1. Identify the change set from the unstaged diff, staged diff, commit, or pull request the user names.
2. Read the change's callers and callees before judging a hunk.
3. Trace changed behavior through the real call path; do not report defects based on plausibility alone.
4. Keep findings focused on regressions or new defects introduced by this change.

## Sweep

Rank findings by impact:

- **Correctness**: wrong behavior, broken error handling, edge cases, races, resource leaks, and contract mismatches.
- **Tests**: missing coverage for a changed branch or meaningful regression; inspect existing test patterns before proposing tests.
- **Design**: unnecessary coupling, duplicated knowledge, or an abstraction that makes the change harder to change safely.
- **Security**: reachable injection, auth, secret exposure, unsafe deserialization, or trust-boundary violations. Escalate non-trivial or Go security work to `security-review` or `go-audit`.

## Reporting

For each finding record:

- `file:symbol` or `file:line`
- what is wrong
- why it matters
- the concrete fix
- evidence from the call path or test

Use severity or rank worst-first, exclude style-only nits, and end with tests actually run and any coverage gaps.
