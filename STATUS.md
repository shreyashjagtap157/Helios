# Helios Project Status

**As of:** 2026-12-05  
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
- DEC-015: `main` is the sole stable authoritative branch; experiments remain on offshoot branches until reviewed and validated.
- DEC-016: requirement/specification/implementation changes follow the documented research-to-release lifecycle and explicit conflict reconciliation.
- DEC-017: no force-push, fabricated CI check or intentional branch-protection bypass is permitted.

- No training of any model.
- No training, fine-tuning or neural inference outside the NPB.
- No learned cognitive embeddings; only reviewed, digest-pinned perception weights may be admitted to the NPB deployment.
- Explicit knowledge acquisition and revision are permitted.
- Reasoning and privileged hardware execution must be separated.
- User authority and independent action policy are mandatory.
- No custom kernel until a demonstrated need justifies it.

## Repository governance findings

- `main` is the sole stable authoritative branch by approved DEC-015.
- `dev` is synchronized with `main` at the time of the latest branch synchronization and is transitional; it is not a second authority.
- PR #117 (symbolic core, NPB, ephemeral memory, roadmap and governance) was merged into `main` on 2026-11-29 as merge commit `0015a36dc8169f2cf35f34f55bf00b7fee4a88d8`. The merged work is specification/documentation only; it did not implement a runtime.
- The final PR #117 head passed hosted repository validation (run 46276702891), and the merge commit passed post-merge validation (run 46276787203).
- The repository workflow publishes one stable `docs` check. A November 2 server-side readback reported legacy required contexts (`check`, `test`, `clippy`, `fmt`); later PR metadata reported a blocked mergeability state, but the merge API accepted the merge. Current branch-protection settings cannot be independently read through the available integration, so their exact present state is unresolved.
- PR #117's two perception-schema findings (digest binding and unique candidate identifiers) were addressed through HEL-PER-009..011, a semantic validation contract and explicit negative/positive test requirements; both review threads were resolved before merge.
- The merged baseline contains the detailed roadmap, specification/implementation lifecycle, branching/release policy, testing/validation strategy, local deployment plan and semantic observation validation contract.
- The original six research/spike branches were created with `EXPERIMENT.md` scope and exit criteria. The first-domain research branch was merged through PR #120 on 2026-12-05 as `6f3585f86012e4037cc531a733851b696de7980a`; GitHub automatically deleted that source branch. Five focused spike branches remain active: Rust core, Datalog comparison, storage/provenance, ephemeral-memory lifecycle and NPB sandbox feasibility.
- PR #120's repository-validation run 47521954365 passed on its final reviewed head. Post-merge repository-validation runs 47522290589 and 47522343771 both passed on `main` commit `6f3585f86012e4037cc531a733851b696de7980a`.
- The merged first-domain research recommends structured software-project dependency knowledge as the preferred Phase A demonstration domain. This remains a proposal, not an owner-approved project decision. Its synthetic fixture was independently checked for seven positive reachability paths, premise retraction, `both`/`neither`, snapshot filtering and cycle rejection; this is fixture validation, not runtime evidence.
- After the PR #120 merge, `dev` and all five remaining experiment branches were synchronized with current `main` without force-pushing. `dev` is identical to `main`; each remaining experiment branch is zero commits behind.
- Because the current branch-protection configuration is not readable through the available integration, the repository owner should manually audit required checks and confirm that they correspond to actual CI jobs. Do not infer that the legacy check migration was saved.

## Current work phase

Architecture, research and project-governance refinement. The symbolic core, restricted NPB boundary, ephemeral-by-default memory policy, Phase A foundation, semantic observation validation, detailed roadmap and first-domain research artifacts are merged into `main`. The first-domain research is a recommendation only; it does not select or approve a Phase A domain. Five focused technology/security/lifecycle spike branches remain active and contain research plans; no runtime implementation has started. Phase A remains unimplemented; Rust and Datalog engine choices remain candidates pending bounded comparison spikes. No Rust workspace, runtime, model deployment, cognitive memory subsystem or hardware integration has been created.

## Evidence policy

No progress percentage is reported. A project phase changes only when its exit criteria have reproducible evidence.
