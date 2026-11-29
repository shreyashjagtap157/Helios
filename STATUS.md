# Helios Project Status

**As of:** 2026-11-29  
**Overall status:** Concept and specification only  
**Implementation:** Not started

## Verified facts

- The intended project is a personal cognitive computing framework.
- It has a strict non-training requirement.
- Frozen pretrained-model inference is permitted only in the isolated NPB for perception; neural cognition remains prohibited.
- It is intended to maintain explicit knowledge and memory, reason, plan and evaluate its own conclusions.
- It is intended to interact with hardware for user-authorized requests.
- A wider operating-system ecosystem is a long-term goal.
- The project should begin with existing languages and an existing host operating system.
- No implementation has started.

## Not implemented

- No cognitive runtime.
- No reasoning engine.
- No knowledge base.
- No persistent memory subsystem.
- No natural-language parser.
- No planning engine.
- No device inventory or hardware broker.
- No hardware drivers or device adapters.
- No operating system or distribution.
- No application or plugin runtime.
- No Helios runtime conformance suite or validated capability benchmarks.

## Current approved constraints

- DEC-012: frozen foundation models are permitted only as isolated perception peripherals producing untrusted observations.
- DEC-013: cognitive memory is ephemeral by default; durable cross-task/session retention is opt-in.
- DEC-014: PerceptionObservation v1 uses JSON Schema 2020-12, RFC 8785 JCS canonicalization and SHA-256 digests.

- No training of any model.
- No training, fine-tuning or neural inference outside the NPB.
- No learned cognitive embeddings; only reviewed, digest-pinned perception weights may be admitted to the NPB deployment.
- Explicit knowledge acquisition and revision are permitted.
- Reasoning and privileged hardware execution must be separated.
- User authority and independent action policy are mandatory.
- No custom kernel until a demonstrated need justifies it.

## Repository governance findings

- `main` is the sole stable authoritative branch by approved DEC-015.
- `dev` remains synchronized with the former `main` baseline and is transitional; it is not a second authority.
- `architecture/symbolic-core-npb-ephemeral-memory-2026-11-05` contains a specification-only proposal originally 13 commits ahead of `main`, tracked by PR #117.
- PR #117's hosted repository validation workflow passed on its submitted commits, but its latest commit has no legacy commit-status contexts. GitHub reports the PR as mergeable at the diff level but blocked by required checks.
- The repository workflow currently publishes one stable `docs` check. Protected `main` still expects legacy `check`, `test`, `clippy` and `fmt` contexts. This mismatch requires owner action in GitHub branch protection settings; no fake checks or bypass are permitted.
- PR #117 received two actionable review findings on the perception schema: bind `capture.content_ref` to `capture.raw_input_sha256`, and reject duplicate candidate identifiers. The specification branch now defines mandatory semantic admission checks and adds HEL-PER-009 through HEL-PER-011 plus a dedicated semantic validation contract. These changes require fresh CI and review confirmation.
- The architecture branch now contains detailed project lifecycle, branching, testing, deployment and roadmap documents. It remains experimental until merged.
- The current GitHub connector cannot update protected-branch settings; an earlier sudo-mode/MFA challenge also prevented saving the check migration. The repository owner must reconcile required checks with the actual workflow.

## Current work phase

Architecture, research and project-governance refinement. The symbolic core, restricted NPB boundary, ephemeral-by-default memory policy, Phase A foundation and semantic observation validation are specified. The detailed roadmap and lifecycle policies are proposed on the experimental branch. Phase A remains unimplemented; Rust and a Datalog engine remain candidates pending a bounded comparison spike. No Rust workspace, runtime, model deployment, cognitive memory subsystem or hardware integration has been created.

## Evidence policy

No progress percentage is reported. A project phase changes only when its exit criteria have reproducible evidence.
