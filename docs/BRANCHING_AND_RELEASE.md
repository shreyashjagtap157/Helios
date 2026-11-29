# Branching, Integration and Release Policy

## 1. Branch authority

- `main` is the only authoritative stable branch.
- A change is stable only after review, required CI, acceptance validation and merge.
- Every other branch is provisional. It may contain experiments, incomplete work, alternative designs or breaking changes.
- Branch existence, green local tests or a passing documentation check does not make a change stable.
- Do not use a permanent `dev` branch as a second source of truth. Existing `dev` is retained temporarily for compatibility and should be retired only after confirming no workflow or automation depends on it.

## 2. Branch naming

Use short-lived, purpose-specific branches:

- `research/<topic>` — literature review, feasibility, benchmark design and research notes.
- `spike/<component>-<question>` — disposable technical feasibility experiment.
- `feature/<requirement-or-capability>` — implementation of approved requirements.
- `architecture/<decision-or-boundary>` — architecture proposal and ADR work.
- `fix/<issue-or-regression>` — defect correction.
- `docs/<subject>` — documentation-only work.
- `integration/<milestone>` — temporary integration of multiple reviewed branches.

Branch names should be lowercase, hyphenated and scoped. Do not create branches for vague topics without a question, owner, deliverable and exit criterion.

## 3. Standard branch lifecycle

1. Start from the latest `main`.
2. Create one branch for one coherent objective.
3. Keep the branch focused and reasonably short-lived.
4. Pull/rebase from `main` as needed; never force-push shared branches or rewrite published history.
5. Open a draft PR early when architectural feedback is useful.
6. Keep implementation, tests and documentation synchronized.
7. Resolve conflicts by understanding both semantics; never accept one side mechanically.
8. Run required checks against the final PR head.
9. Resolve blocking reviews and verify branch protection.
10. Merge through the protected PR path.
11. Confirm the merge commit and post-merge CI on `main`.
12. Delete the short-lived branch only after merge and evidence are preserved.

## 4. Main-branch admission criteria

A PR may merge only when:
- Its scope is approved and linked to requirements/decisions.
- Its specification is unambiguous and current.
- Tests cover expected behavior, boundaries, failures and regressions.
- All required CI checks pass on the exact head SHA.
- Blocking review comments are resolved.
- Security and non-training compliance are assessed.
- Documentation and changelog are synchronized.
- Any data/API/schema migration is tested and reversible.
- The feature has a disablement or rollback path where applicable.
- The PR does not misrepresent implementation maturity.

Documentation-only PRs still require link, schema, requirement-register and repository-governance checks.

## 5. Experiments

Experiments must state:
- Hypothesis/question.
- Baseline and alternatives.
- Inputs, datasets/fixtures and environment.
- Metrics and stopping criteria.
- Reproducibility instructions.
- Dependency/license review.
- Result: supported, rejected, inconclusive or deferred.
- Whether the result changes a requirement or decision.

Failed experiments remain useful evidence. Do not merge experimental code into `main` just to preserve the result; preserve the branch, PR, benchmark report or a concise research record.

## 6. Merge strategy

Prefer squash merge for small self-contained feature branches when the PR description captures the change. Use merge commits when preserving a meaningful multi-commit history materially helps auditability. Rebase merge is permitted only when it does not rewrite shared/public history.

Never force-push `main`, never bypass branch protection to make a merge appear green, and never merge a PR with unresolved blocking findings or missing required checks.

## 7. Release tags and local versions

- Use semantic versioning for externally consumed runtime/API packages once a supported release exists.
- Until a runtime exists, label repository milestones as design/specification revisions rather than software releases.
- Tag only a commit that has passed release validation.
- Keep release notes tied to the exact tag/commit.
- Preserve model, schema, database and configuration compatibility metadata.
- A local package must include checksums, SBOM, dependency/license manifest, supported platform, installation instructions, upgrade/rollback instructions and known limitations.

## 8. Existing repository transition

At the time this policy was first introduced, `main` was the stable baseline and `architecture/symbolic-core-npb-ephemeral-memory-2026-11-05` held a 13-commit specification-only proposal under PR #117. PR #117 was subsequently merged into `main` as `0015a36dc8169f2cf35f34f55bf00b7fee4a88d8`. The merged work remains documentation/specification only; no runtime was implemented.

The repository previously reported a mismatch between legacy required status contexts (`check`, `test`, `clippy`, `fmt`) and the current workflow's single `docs` check. The PR merge API accepted the merge even though its earlier mergeability state was blocked. The exact branch-protection configuration must still be manually audited because the available integration cannot read it. Never fabricate check names or intentionally bypass protection. Require the real checks applicable to the current codebase.
