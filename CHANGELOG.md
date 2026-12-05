# Changelog

## 2026-12-05 — First-domain research and handoff

- Merged PR #120 as `6f3585f86012e4037cc531a733851b696de7980a`, adding a comparative first-domain research report and a synthetic software-dependency fixture. This is non-normative research; structured software-project dependency knowledge remains a recommendation, not an approved Phase A domain.
- Addressed the review finding about recursive reachability on cyclic input by defining a fixture-specific DAG admission invariant and cycle/self-edge rejection cases.
- Independently checked the fixture's seven positive reachability paths, premise-retraction result, both/neither states, current/historical snapshot distinction and cycle rejection. This did not test a Helios runtime.
- Added a dated continuation handoff and refreshed repository status/branch registers. Five technology, storage, memory and NPB spike branches remain active; no runtime implementation has started.


## 2026-11-29 — Stable specification baseline integrated
- Reconciled the master specification's initial vertical slice with the approved Phase A boundary: the first milestone is symbolic facts/provenance/rules/contradiction/ephemeral memory; planning and mock device actions are deferred to a later separately gated milestone.

- Merged PR #117 into `main` as `0015a36dc8169f2cf35f34f55bf00b7fee4a88d8`.
- Confirmed post-merge repository validation workflow success on the merge commit (run 46276787203).
- Created six research/spike branches from the new stable `main` baseline; they contain no runtime implementation yet.
- The project remains in research/specification refinement; Phase A implementation has not started.

## 2026-11-29 — Project lifecycle, roadmap and integration governance

- Expanded the master roadmap into evidence-gated phases from repository governance and requirements through research, specifications, spikes, symbolic core, knowledge/memory, reasoning, interaction, optional perception, action execution, hardware, local deployment and future OS evaluation.
- Added controlled specification/implementation lifecycle, conflict-resolution and documentation synchronization procedures.
- Added stable-`main` branching, PR integration, testing/validation and local deployment policies.
- Added explicit semantic observation validation requirements for content digest binding, unique candidate IDs and typed reference integrity; JSON Schema alone does not enforce these cross-field invariants.
- Recorded DEC-015 through DEC-017 for stable-main governance and evidence-preserving integration.
- Updated issue/backlog templates and compliance references to reflect the restricted NPB perception exception without weakening the no-training/no-neural-cognition rules.
- Added authoritative references for container isolation, least privilege, SQLite persistence and Datalog semantics.
- Reconciled the master specification's initial vertical slice with the approved Phase A boundary; planning and mock device actions are later milestones.
- No runtime implementation was started; all new implementation and deployment phases remain plans.

## 2026-11-05 — Symbolic core, perception boundary and ephemeral memory specification

- Approved DEC-012: frozen foundation-model inference is confined to an isolated, local-only, network-denied NPB and produces only untrusted observations with no authority.
- Approved DEC-013: cognitive memory is ephemeral by default; durable cross-task/session retention is explicit opt-in and isolated from safety/action audit records.
- Approved DEC-014: PerceptionObservation v1 is JSON Schema 2020-12 with RFC 8785 JCS canonicalization and SHA-256 integrity digests.
- Revised the master specification, requirements register, non-training compliance policy, research register, roadmap, status and README.
- Added the machine-readable PerceptionObservation schema, NPB architecture contract and bounded Phase A plan.
- No runtime, Rust workspace, model deployment or hardware integration was implemented.

## 2026-11-02 — Repository validation hardening

- Expanded the dependency-free validator to scan CODEOWNERS for stale project references.
- Added exact checks for workflow push and pull-request target branches, the single permitted docs job, job-level read-only permissions and a bounded timeout.

## 2026-11-02 — Protected check migration status

- Verified successful `docs` jobs on both `main` (run 41469285815) and `dev` (run 41469294548) for commit `1f54a2cc24c55944fec68180029262e96522dc79`.
- Verified successful `docs` jobs on both `main` (run 41469777104) and `dev` (run 41469788857) for commit `6a82b867dcceee22fc1262da4b5eae92e863df69`.
- The GitHub sudo-mode passkey/MFA challenge prevented saving the required-check replacement; the server-side branch readback still shows `check`, `test`, `clippy` and `fmt`.

## 2026-11-02 — Documentation CI runner stabilization

- Pinned the validation runner to Ubuntu 24.04 after the initial hosted run emitted an ubuntu-latest migration notice.
- Added a validator assertion so future workflow changes cannot silently restore the moving runner label.

## 2026-11-02 — Documentation CI gate

- Added a dependency-free Ruby repository validator for required files, stale project references, issue-form YAML, workflow safety, local Markdown links and non-training requirement IDs.
- Added a GitHub Actions workflow with read-only token permissions, SHA-pinned checkout and a stable `docs` job check.
- Added local validation instructions; the workflow's first hosted run and branch-protection update remain pending verification.

## 2026-11-02 — Non-training assurance refinement

- Explicitly prohibited local and remote model inference, including optional or indirect model-service paths.
- Added dependency-admission criteria covering transitive dependencies, optional features, SDKs, plugins, OS services, network calls and build artifacts.
- Added requirements for SBOM generation, model-asset checks and auditable dependency review when implementation begins.

## 2026-11-02 — Repository governance cleanup

- Removed the remaining obsolete project references from GitHub issue templates, CODEOWNERS, pull-request guidance, NOTICE and contributor documentation.
- Converted the issue templates to GitHub's YAML issue-form format with .yml filenames and required top-level name, description and body keys.
- Replaced toolchain-specific contribution checkboxes with evidence-based Helios review criteria.
- Recorded the mismatch between protected-branch required checks and the absence of repository-owned CI workflows.

## 2026-11-02 — Helios design baseline reset

- Re-established Helios as a personal cognitive computing framework.
- Corrected project phase to concept/specification only; no implementation has started.
- Adopted strict exclusion of all model training, fine-tuning, pretrained-model inference and learned embedding dependencies.
- Added hardware interaction as a first-class target capability with independent action authorization and safety enforcement.
- Added the long-term operating-system ecosystem vision.
- Replaced the mixed project documentation with a canonical Helios master specification and supporting project-control records.
- Removed obsolete implementation artifacts and unreviewed mixed archives from the current project tree while preserving Git history.
