---
name: thematic-git
description: "Apply GitLab Flow to project branches, environment promotion, releases, and accumulated work; use when choosing a branch workflow, preparing a release, or organizing changes into thematic commits."
license: MIT
---

# Thematic Git workflow

Keep the workflow as small as the change permits. Add branches, promotions, or automation only for a concrete review, release, or collaboration need; complexity in branch structure creates the same maintenance risk as complexity in code.

Use the lightest flow that fits the project. For a solo developer with direct, low-risk changes, use the pragmatic solo-dev flow below. For work needing review, collaboration, staged deployment, or parallel features, use GitLab Flow. Adapt either path to the repository's existing release setup; do not add permanent branches without a concrete need.

## Pragmatic solo-dev flow

For a solo developer working in a project where direct changes are safe:

1. Work directly on `main` for a small, isolated change when the project has no review or branch-protection requirement. Otherwise, make a short-lived topic branch from `main`.
2. Keep the change focused, run the relevant checks, and make thematic commits. Use partial staging when the worktree contains multiple independent themes.
3. Keep `main` in a working, tested state. Push or back it up according to the project's normal practice.
4. Release from a known-good `main` commit using the project's existing tag, package, or deployment process. Add staging or release branches only when the project actually needs them.

Switch to topic branches and review before integration when changes are risky, cross-cutting, externally contributed, or need independent review. Use the full promotion flow below when releases pass through multiple environments or supported versions.

## Branch and promotion flow

1. Inspect the repository's existing branch protections, CI, release process, deployment environments, and contributor instructions. Preserve established conventions unless the user asks to change them.
2. Start each feature, fix, or maintenance task on a focused branch from the current `main` (or the repository's documented integration branch). Use an issue or task reference in the branch name when available.
3. Keep the branch short-lived and scoped to one coherent outcome. Commit changes as they are ready, run relevant checks, and submit them for review through the project's normal process.
4. Before merging or integrating a topic branch, run `code-review` against the branch diff. Before committing a direct `main` change that is risky or user-requested for review, run `code-review` against the staged diff. Low-risk direct changes do not require a branch or automatic review gate.
5. Integrate reviewed, passing work into `main`. Treat `main` as the source of truth for ongoing development; avoid a separate `develop` branch unless the project already depends on one for a concrete reason.
6. Promote a tested `main` revision through existing pre-production environments (for example, test, staging, acceptance) in order. Prefer deploying the same commit at each stage. Promote to production only after the project's required checks and approvals pass.
7. If deployments require an explicit production branch, update it from the exact revision being released from `main`; keep it a promotion/release pointer, not a second development line. If deployments use tags or a release pipeline instead, follow that existing mechanism rather than adding a production branch.
8. For supported older releases or maintained API versions, use a release branch only when ongoing independent fixes are required. Apply fixes to the oldest applicable supported line and forward-port them to newer supported lines and `main`, ensuring each line receives the fix.

## Accumulated changes and thematic commits

Before committing accumulated or agent-produced work, inspect `git status` and the diff, including staged and unstaged changes. Preserve unrelated work and never discard it.

Group changes into the smallest set of coherent thematic commits. A commit should explain one logical change—such as one bug fix, one feature, or its directly necessary tests/docs—not merely bundle files by directory. Separate unrelated fixes, formatting, generated output, or independent documentation changes when they can stand alone.

When a working tree mixes themes, stage only the intended hunks with `git add -p` (or stage selected paths with `git add <path>`), inspect the staged diff, and commit that theme before proceeding. When one hunk still mixes themes, split it: `s` divides it into smaller hunks in interactive mode, and `e` (or `git add -e <path>`) opens the patch for line-level staging of individual lines. Use `git restore --staged -p` to unstage selected hunks if needed; leave the worktree content intact. Repeat until each coherent theme has its own commit. Partial commits are expected when needed to keep commits reviewable and independently understandable.

Do not split a change across commits if doing so leaves an intermediate commit misleading, broken, or dependent on an uncommitted hunk. Keep required code and tests together, and order dependent commits so each builds on earlier commits. Before each commit, verify the staged diff contains only its intended theme; after committing, check status and continue with remaining changes.

Use concise imperative commit subjects that describe the outcome. Include issue references when the repository convention supports them. Do not rewrite or amend existing commits unless explicitly requested.

## Completion check

Confirm every intended change is accounted for in a thematic commit or intentionally left uncommitted; each commit has a focused staged diff; required tests/checks pass; and the resulting branch is ready for the repository's review or promotion path.
