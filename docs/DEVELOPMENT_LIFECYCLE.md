# Helios Development Lifecycle

**Status:** Proposed project-governance policy.  
**Authority:** `HELIOS_MASTER_SPEC.md` defines product requirements; approved decisions in `DECISIONS.md` record owner choices.  
**Purpose:** Ensure research, specifications, implementation, testing, validation, documentation and local releases evolve as one controlled system.

## 1. Governing principles

1. Requirements precede implementation. Code must trace to an approved requirement, a bounded experiment or an explicitly approved maintenance task.
2. Specifications are living controlled artifacts, not one-time plans. New evidence may change them, but changes must be reviewed and recorded.
3. The master specification is normative. Supporting documents may elaborate it but must not silently contradict it.
4. Implementation evidence never retroactively makes an underspecified behavior correct. Resolve the specification first, then implement or migrate.
5. Preserve history. Never silently rewrite approved decisions, released behavior or evidence.
6. A feature is not complete because it compiles, has a passing unit test or exists in a branch.
7. Unknown, unsupported, timed-out, conflicting and failed states remain distinct.
8. The stable branch contains only integrated, reviewed, validated work.
9. Research conclusions, assumptions, proposals, decisions and implementation facts must be labeled separately.
10. Security, privacy, non-training compliance and user authority are cross-cutting acceptance conditions.

## 2. Requirement lifecycle

Every requirement follows:

`Idea → Intake → Research → Proposal → Review → Approved → Specified → Implemented → Tested → Validated → Released → Maintained/Retired`

A requirement record must contain:
- Stable identifier (never recycle an ID).
- Short normative statement using MUST/SHOULD/MAY consistently.
- Rationale and user-visible outcome.
- Source: owner request, research finding, defect, security finding or dependency.
- Scope and explicit non-goals.
- Preconditions, inputs, outputs and state transitions.
- Error, timeout, cancellation and recovery behavior.
- Security, privacy, authority and retention implications.
- Dependencies and affected interfaces/schemas.
- Acceptance criteria that can be observed and reproduced.
- Trace links to design, implementation, tests, validation evidence and release notes.
- Status, owner decision and revision history.

### 2.1 Requirement states

- **Idea:** captured but not researched.
- **Researching:** evidence and alternatives are being examined.
- **Proposed:** a concrete candidate requirement exists.
- **Approved:** owner accepts the intent and scope.
- **Specified:** semantics and acceptance criteria are sufficiently precise.
- **Implemented:** code exists on a development branch.
- **Tested:** named tests have actually run and results are recorded.
- **Validated:** acceptance evidence demonstrates the requirement in its supported environment.
- **Released:** included in a versioned local package with recovery instructions.
- **Deferred / Rejected / Superseded:** retained with rationale; never silently erased.

## 3. Research before design

For each material feature:

1. State the problem and the observable user outcome.
2. Search primary sources: standards, official manuals, original papers, maintained upstream projects and issue trackers.
3. Record publication/version/date and whether the source is normative, empirical, advisory or promotional.
4. Identify existing approaches and their assumptions.
5. Compare at least one viable alternative where the choice is consequential.
6. Inspect licenses, maintenance activity, platform support, security advisories, transitive dependencies and offline behavior.
7. Record performance or feasibility evidence from a representative prototype where claims depend on it.
8. State limitations and unanswered questions.
9. Separate source facts from Helios interpretation and owner preference.
10. Add conclusions and follow-up questions to `docs/RESEARCH_REGISTER.md`.

Do not adopt a technology merely because it appears in the research register. Adoption requires an explicit decision and a reproducible evaluation.

## 4. Specification package

Before implementation starts, create or update the following as applicable:

- Master specification: externally observable behavior, normative constraints and requirement IDs.
- Architecture decision record: alternatives, decision, rationale, consequences and supersession.
- Component specification: responsibilities, state, inputs, outputs, invariants and failure semantics.
- Interface contract: types, serialization, versioning, compatibility and trust boundaries.
- Data model/schema: identity, provenance, lifecycle, validation and migration.
- Threat model: assets, actors, trust boundaries, abuse cases and mitigations.
- Test specification: positive, negative, boundary, property, fault and acceptance cases.
- Phase plan: tasks, dependencies, deliverables, exit criteria and exclusions.
- Research register: evidence supporting choices.
- Status: what is actually implemented and verified.

A specification is ready only when two independent implementers could build compatible behavior without guessing about critical semantics.

## 5. Implementation workflow

For each feature branch:

1. Rebase or update from current `main` without rewriting shared history.
2. Link the branch to requirement IDs and a scoped issue/plan.
3. Implement the smallest vertical slice that exercises the contract end to end.
4. Keep privileged operations behind independently enforced interfaces.
5. Add tests alongside code, not after the feature is considered finished.
6. Keep dependency additions explicit; record exact versions, licenses and features.
7. Add observability without leaking secrets or unnecessary personal data.
8. Update implementation status only after inspecting the actual code and test evidence.
9. Run formatting, static analysis, unit, integration, contract, security and acceptance checks relevant to the change.
10. Record known gaps; do not hide them behind TODOs or claims of completion.

### 5.1 When implementation contradicts an existing specification

A contradiction is a design event, not permission to quietly alter code or documentation.

1. Stop the affected integration path; do not merge around the contradiction.
2. Capture the failing behavior, minimal reproduction, affected requirement IDs and exact source/spec versions.
3. Classify the cause:
   - implementation defect;
   - ambiguous or incomplete specification;
   - genuinely incompatible requirements;
   - new research invalidating an earlier assumption;
   - external dependency/platform behavior change;
   - test defect or incorrect test oracle.
4. Determine whether the existing requirement is normative, an approved decision, a proposal or an obsolete note.
5. Produce alternatives, including preserving the old contract, changing the new feature, versioning the interface or explicitly superseding the old requirement.
6. Evaluate security, privacy, migration, reproducibility, performance and backward-compatibility consequences.
7. Record an ADR or decision-register change. Preserve the old decision as superseded; never delete its history.
8. Update the master spec and stable requirement IDs. Add new IDs for new obligations; do not repurpose old IDs.
9. Update schemas, component specs, diagrams, roadmap, test cases, migration notes and affected examples.
10. Implement the approved resolution on the feature branch.
11. Add a regression test reproducing the original contradiction.
12. Run the full affected test matrix and cross-component integration suite.
13. Update README, STATUS and CHANGELOG only with the correct state and evidence.
14. Submit a PR explaining the contradiction, selected resolution, migration and validation.
15. Merge only after all gates pass.

### 5.2 Compatibility rules

- Additive optional fields may be backward compatible only if old consumers safely ignore them and unknown-field policy permits it.
- Changing field meaning, authority, default retention, ordering, canonicalization, failure semantics or permission behavior is a breaking change even if the type is unchanged.
- Breaking changes require a new schema/API major version or an explicitly justified migration path.
- Never reinterpret historical records using new semantics without versioned migration.
- Preserve raw evidence and derivation links; corrections create new versions/events.
- A migration must be deterministic, restart-safe, idempotent where possible and tested on copies of real-shaped data.

## 6. Documentation synchronization

For every accepted change, inspect and update all affected artifacts:

| Artifact | Update when |
|---|---|
| `HELIOS_MASTER_SPEC.md` | Normative behavior, requirements, architecture or constraints change |
| `DECISIONS.md` | An owner-approved choice is made, changed or superseded |
| `ROADMAP.md` | Phase order, dependency, scope or exit criteria change |
| Component/architecture docs | Interfaces, responsibilities, trust boundaries or data flow change |
| Schemas/contracts | Serialized representation or compatibility changes |
| `docs/RESEARCH_REGISTER.md` | New research, source, comparison or adoption evidence appears |
| `docs/NON_TRAINING_COMPLIANCE.md` | Dependency, model, artifact or inference boundary changes |
| `STATUS.md` | Verified project state or milestone evidence changes |
| `README.md` | User-facing purpose, setup, supported capability or navigation changes |
| `CHANGELOG.md` | User-visible or developer-relevant accepted change is merged/released |
| `SECURITY.md` | Security reporting, threat model or security practice changes |
| `CONTRIBUTING.md` and PR template | Development workflow or required evidence changes |

Do not update every document mechanically. Record why a document is affected or explicitly mark it unaffected in the PR checklist.

## 7. Pull request and integration gate

A PR must include:
- Problem and intended outcome.
- Requirement IDs and decision references.
- Scope and non-goals.
- Architectural/data-flow changes.
- Compatibility and migration impact.
- Dependency and license changes.
- Security, privacy, non-training and action-authority impact.
- Tests added and exact commands/results.
- CI run links.
- Known limitations and residual risks.
- Documentation updated.
- Rollback or disablement path.

Reviewers check correctness, specification alignment, test quality, maintainability, security boundaries, provenance, deterministic behavior and documentation synchronization.

The integration gate requires:
- All required CI checks green.
- All blocking review findings resolved.
- No unexplained requirement/spec/test mismatch.
- No unresolved merge conflict.
- Acceptance tests passing.
- Migration and rollback reviewed.
- No prohibited dependency or unapproved model artifact.
- Explicit approval for changes to foundational constraints.

## 8. Research and implementation feedback loop

After every prototype, benchmark, failure or user trial:

1. Record observed result and environment.
2. Compare it with the hypothesis and acceptance criteria.
3. Update the research register.
4. Decide whether the spec remains valid.
5. If the spec changes, use the contradiction process above.
6. Update roadmap estimates/dependencies and risk register.
7. Preserve failed experiments and negative results.
8. Do not promote an experiment into a supported capability without repeatable validation.

## 9. Completion and evidence

A milestone report contains requirement coverage, code references, tests actually run, CI links, benchmark methodology/results, security review, known limitations, unresolved risks, migration and rollback evidence, and next dependencies.

The words implemented, tested, validated and released must not be used interchangeably. A test that was not run is not a passing test. A green documentation workflow is not evidence that the cognitive runtime works.
