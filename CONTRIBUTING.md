# Contributing to Helios

Helios is currently a personal concept and specification project. No implementation has started.

## Current contribution scope

Useful contributions at this stage include:
- Research summaries with authoritative sources.
- Architecture alternatives and trade-off analysis.
- Requirement clarifications.
- Non-training reasoning prototypes proposed for later evaluation.
- Hardware and OS security analysis.
- Threat models and safety requirements.
- Reproducible benchmark designs.

Do not create implementation scaffolding and describe it as a working Helios subsystem.

## Evidence standards

Research contributions must record sources, versions, dates, assumptions and limitations. Technical claims must distinguish documented facts from proposals.

Before submitting documentation or repository-governance changes, run `ruby scripts/validate_repository.rb` and report the exact result. The GitHub Actions workflow runs the same check for pushes and pull requests targeting `main`.

When implementation begins, every change must identify requirements, tests, results, failure cases, security implications and known limitations.

## Non-training dependency review

Before proposing a library, SDK, plugin, operating-system service or external service, review [docs/NON_TRAINING_COMPLIANCE.md](docs/NON_TRAINING_COMPLIANCE.md). The review must cover transitive dependencies, optional features, build scripts, model assets, network destinations and offline behavior. Unknown behavior is a reason to defer or reject a dependency, not an assumption of compliance.

## Scope discipline

Do not introduce training, fine-tuning, adaptation, learned cognitive embeddings or model inference outside the approved NPB. Any NPB dependency/artifact requires the full admission and isolation review in the compliance policy. Do not add privileged device-control paths without an explicit capability and safety design.

The master specification is authoritative. Update the decision and status registers when an approved project decision or verified state changes.

## Branch and change workflow

- `main` is the only stable branch. Create a focused offshoot branch from current `main` for research, spikes, architecture or feature work.
- Do not push experiments directly to `main`; use a pull request.
- Every change must identify requirement IDs, decision references, scope and exit criteria.
- If implementation conflicts with a specification, stop integration and follow [docs/DEVELOPMENT_LIFECYCLE.md](docs/DEVELOPMENT_LIFECYCLE.md).
- Follow [docs/BRANCHING_AND_RELEASE.md](docs/BRANCHING_AND_RELEASE.md) and [docs/TESTING_AND_VALIDATION.md](docs/TESTING_AND_VALIDATION.md).
- Never force-push shared history, bypass branch protection or fabricate required CI checks.

## AI-assisted contributions

AI-assisted research, design, code, tests and documentation are permitted when the contributor discloses their use. Contributors remain responsible for every submitted line and claim.

In the pull request description, state:
- Whether generative AI or coding agents were used.
- The tool/model and version where practical.
- Which parts they assisted with (research, design, code, tests, documentation or review).
- What human review and independent validation were performed.

Do not submit autonomous bulk changes, unverified generated code, fabricated test evidence, secrets, or material with unknown provenance. Contributors must understand and be able to explain their changes, verify source and licence compatibility, run relevant tests, inspect security implications and respond personally to review feedback. Project-specific rules and upstream licences take precedence.

If no generative AI was used, say: "AI assistance: none."

