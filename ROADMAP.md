# Helios Master Roadmap

**Status:** Detailed proposed execution plan; no Helios runtime implementation has started.  
**Normative authority:** `HELIOS_MASTER_SPEC.md`.  
**Project control:** `DECISIONS.md`, `STATUS.md`, `docs/DEVELOPMENT_LIFECYCLE.md`, `docs/BRANCHING_AND_RELEASE.md`.  
**Rule:** A phase advances only when its exit criteria have reproducible evidence. Dates and progress percentages are not used as substitutes for evidence.

## 1. Roadmap strategy

Helios is a personal, local-first cognitive computing framework. Its reasoning, planning, decisions, knowledge revision and memory governance are symbolic and deterministic. Frozen foundation-model inference, if used at all, is confined to the isolated Neural Perception Boundary (NPB) and produces untrusted candidate observations only. Cognitive memory is ephemeral by default; durable retention requires explicit scoped authorization. Privileged hardware operations are independently enforced.

The project is built incrementally on an existing host operating system. A custom kernel, desktop environment, broad multimodal capability, autonomous hardware control and general-purpose natural-language understanding are not initial deliverables.

### 1.1 Development order

`Governance → Requirements → Research → Architecture → Contracts → Feasibility spikes → Vertical slice → Core subsystems → Interaction → Optional perception → Planning/action → Hardware → Local productization → OS ecosystem evaluation`

Do not reverse this order merely to make the repository look more complete.

### 1.2 Stable versus experimental work

- `main` is the only stable authoritative branch.
- Research, spikes, architecture proposals and implementation features live on short-lived branches.
- A branch may be merged only after its scope, specifications, tests, validation, documentation and rollback are reviewed.
- An experiment that fails is retained as research evidence, not merged as production code.
- Existing `dev` is transitional only; it must not become a competing source of truth.

See `docs/BRANCHING_AND_RELEASE.md`.

## 2. Phase 0 — Repository governance and project baseline

**Goal:** Establish a trustworthy starting point before changing the architecture or writing runtime code.

### 0.1 Repository inventory
- Enumerate every tracked file and classify it as normative specification, supporting design, policy, schema, test/validator, governance, historical record or generated artifact.
- Enumerate all branches, tags, open/closed PRs, commit histories and CI workflows.
- Compare branch trees and identify duplicate, divergent or stale documents.
- Verify default branch, protection requirements and available merge permissions.
- Record baseline commit SHA and exact repository tree.

### 0.2 Document authority
- Keep `HELIOS_MASTER_SPEC.md` as the normative requirement and architecture authority.
- Keep `DECISIONS.md` as the approved-decision history; decisions are never silently overwritten.
- Keep `ROADMAP.md` as sequencing and phase exit criteria, not an alternate source of requirements.
- Keep `STATUS.md` as verified present state only.
- Keep `CHANGELOG.md` as accepted repository changes, with implementation/release status clearly stated.
- Keep component contracts and schemas under `docs/` and `schemas/`.
- Keep research sources and adoption evidence in `docs/RESEARCH_REGISTER.md`.
- Keep non-training controls in `docs/NON_TRAINING_COMPLIANCE.md`.

### 0.3 Governance controls
- Define branch naming and PR gates.
- Define requirement ID lifecycle and change-control rules.
- Define review checklist and evidence format.
- Align GitHub required status contexts with actual workflows.
- Ensure branch protection cannot be bypassed by ordinary development.
- Require documentation validation on every PR.
- Add code/build/test workflows only when implementation exists and can be genuinely tested.

### 0.4 Baseline evidence
- Run the current repository validator on a clean checkout.
- Parse every JSON/YAML document with an appropriate parser.
- Verify all local Markdown links.
- Verify requirement and decision IDs are unique.
- Record unresolved review comments and branch-protection mismatches.

**Deliverables:** repository audit, document authority policy, branching policy, development lifecycle, baseline validation report.

**Exit criteria:** one agreed stable baseline; all open branch differences classified; no undocumented authority conflicts; CI's real check names and branch-protection requirements reconciled.

## 3. Phase 1 — Problem definition and bounded use cases

**Goal:** Define the first useful problem Helios will solve, not the entire long-term vision.

### 1.1 User and operating context
- Confirm the initial user profile: one local user.
- Inventory actual target hardware: CPU architecture, core count, RAM, storage, GPU/NPU if present, firmware, peripherals and thermal/power limits.
- Identify host operating systems available for development and deployment.
- Define offline requirements and which optional sources may use a network.
- Define privacy classification and data retention defaults.

### 1.2 Use-case catalogue
For each candidate use case, record:
- User goal and trigger.
- Input forms and source trust.
- Required knowledge domain.
- Required reasoning methods.
- Expected output/action.
- Ambiguity and clarification behavior.
- Failure and unknown behavior.
- Risk class and permissions.
- Latency, memory and storage budget.
- Test fixtures and measurable success criteria.

### 1.3 Select the first domain
Choose a bounded domain with:
- Explicit facts and relations.
- Small, inspectable rule set.
- Known correct answers or independently checkable outcomes.
- Contradictory and stale evidence examples.
- Meaningful provenance.
- No need for broad commonsense or open-ended language understanding.

Candidate demonstrations include a personal technical knowledge base, device inventory reasoning or structured project/task knowledge. Select only after comparing data availability and testability.

### 1.4 Define exclusions
The first demonstrator does not attempt:
- unrestricted human-level conversation;
- general intelligence claims;
- unrestricted autonomous agents;
- arbitrary shell execution;
- physical device control;
- model training or neural reasoning;
- mandatory NPB deployment;
- automatic cross-session cognitive memory.

**Deliverables:** use-case catalogue, selected first domain, target hardware profile, non-goals and measurable acceptance statement.

**Exit criteria:** one user problem and one bounded reasoning domain are approved; inputs, outputs and success conditions are testable.

## 4. Phase 2 — Research and technology selection

**Goal:** Reduce architectural uncertainty with source-backed research and small representative experiments.

### 2.1 Symbolic knowledge representation
Research:
- typed entities, relations, claims, events and procedures;
- ontology/schema evolution;
- provenance and lineage;
- temporal validity and event time;
- contradictory claims and belief revision;
- four-valued/paraconsistent evidence handling;
- retraction and dependent conclusion invalidation.

Compare a small number of representations against the selected domain. Avoid committing to a graph database or large knowledge platform before measuring query and update requirements.

### 2.2 Rule and reasoning engine
- Compare Soufflé Datalog with at least one Rust-native or embeddable rule engine.
- Check recursion, stratified negation, termination, determinism, provenance, incremental update behavior and error semantics.
- Compare API/FFI overhead, packaging, supported OS/architectures, license, maintenance and offline behavior.
- Start with one bounded inference path.
- Defer SMT, ASP and general planners until a use case requires them.

### 2.3 Language and runtime
- Rust is the leading candidate for the trusted core, not a final selection until the spike passes.
- Python may be used for research harnesses, dataset preparation and benchmark orchestration, not as a privileged runtime by default.
- C is an interoperability boundary where OS, firmware or vendor APIs require it.
- Evaluate CLI/structured commands before building a GUI.
- Select UI technology only after core contracts stabilize.

### 2.4 Persistence
- Compare SQLite and other embedded stores using representative fact, provenance and event workloads.
- Define transaction boundaries, crash behavior, schema migration and backup/restore.
- Evaluate WAL/rollback-journal trade-offs on the target filesystem; choose durability settings based on the data-loss model, not generic speed claims.
- Separate ephemeral task state, durable user-approved knowledge and security/action audit storage.

### 2.5 Formal methods and solvers
- Define the supported logic fragment.
- Evaluate proof/derivation output and deterministic tie-breaking.
- Define timeout, cancellation, unknown and resource-exhaustion semantics.
- Compare SAT/SMT only for concrete constraint workloads.
- Do not call a solver result a proof unless the selected solver and proof artifact support that claim.

### 2.6 NPB research (optional to Phase A)
- Research local inference runtimes, immutable model manifests and platform support.
- Verify sandbox controls, filesystem/IPC/network denial and resource limits.
- Determine whether classical signal processing/OCR/grammar methods suffice for the first use case.
- Keep NPB optional; it must not become a dependency of the symbolic core.

### 2.7 Technology decision report
For each candidate record:
- exact version and source;
- license and transitive dependency graph;
- maintenance and security posture;
- supported OS/architectures;
- memory/CPU/storage cost;
- determinism/reproducibility;
- offline operation;
- failure semantics;
- integration cost;
- benchmark fixture/results;
- selected/rejected/deferred recommendation.

**Deliverables:** research register, reproducible comparison harnesses, dependency/license report and ADRs for selected technologies.

**Exit criteria:** every Phase A dependency is selected with evidence; unresolved options are explicitly deferred; no unsupported assumption is required to implement the first slice.

## 5. Phase 3 — Normative specifications and contracts

**Goal:** Convert the selected use case into buildable requirements before creating the supported workspace.

### 3.1 Requirements
- Create stable requirement IDs grouped by domain.
- Use normative language consistently.
- Define preconditions, postconditions, invariants and failure states.
- Define resource/time bounds.
- Define privacy, authority and retention behavior.
- Map each requirement to design components and acceptance tests.

### 3.2 Architecture
- Define process/component boundaries.
- Define trusted computing base and untrusted input paths.
- Define core data flow and sequence diagrams.
- Define error propagation and cancellation.
- Define dependency direction; core must not depend on NPB.
- Define capability boundaries for all privileged operations.

### 3.3 Data contracts
- Define IDs, version fields, provenance, timestamps and temporal validity.
- Define canonical serialization only where cryptographic or replay requirements need it.
- Define schema compatibility and migration.
- Define cross-field semantic invariants that JSON Schema cannot express.
- Reject duplicate object keys and invalid canonicalization inputs.
- Distinguish integrity, authenticity and epistemic support.

### 3.4 Memory contracts
- Define task/session scope.
- Define expiry triggers and crash cleanup.
- Define persistence grants with exact scope, purpose, duration and revocation.
- Define derived index/cache deletion.
- Separate action/security audit from cognitive recall.
- Define backup and deletion interactions.

### 3.5 Reasoning contracts
- Define the exact rule language/fragment.
- Define supported negation and recursion.
- Define evidence states and contradiction behavior.
- Define derivation trace format.
- Define premise retraction and dependency invalidation.
- Define deterministic ordering and canonical output.
- Define bounded execution and unknown/timeout outcomes.

### 3.6 Interaction contracts
- Define structured request syntax and type system.
- Define supported grammar and semantic mapping.
- Define ambiguity/clarification rules.
- Define safe response templates.
- Define explicit unsupported-language behavior.

### 3.7 Security and safety
- Threat model assets, actors, trust boundaries and abuse cases.
- Define source trust separately from content validity.
- Define least privilege, local IPC authentication and secret handling.
- Define action risk classes and approval semantics.
- Define audit immutability/retention and emergency stop.
- Define supply-chain/non-training admission checks.

### 3.8 Specification review
- Run requirement-ID and traceability checks.
- Review contradictions across all specs.
- Validate schemas and examples.
- Review each failure mode.
- Obtain explicit owner approval for foundational constraints.
- Freeze a versioned Phase A specification baseline.

**Deliverables:** approved master-spec revision, ADRs, component specs, schemas, threat model, test specification, traceability matrix.

**Exit criteria:** no critical TBDs remain in Phase A; an implementer can build the slice without inventing semantics.

## 6. Phase 4 — Feasibility spikes and prototype experiments

**Goal:** Prove the highest-risk technology assumptions without accidentally creating a production architecture.

### 4.1 Rust core spike
- Create a disposable minimal crate.
- Test target OS toolchain and packaging.
- Evaluate serialization, error types, logging and test tooling.
- Measure startup, memory and CPU.
- Inspect dependency tree and licenses.
- Confirm offline build where feasible.

### 4.2 Rule engine spike
- Use one shared fixture with typed facts and provenance.
- Compare Soufflé and one Rust-native candidate.
- Test duplicate facts, recursion, negation and deterministic result ordering.
- Capture derivation/provenance information.
- Measure update/query latency and memory.
- Record limitations; select one engine only.

### 4.3 Storage spike
- Implement only the required schema.
- Test atomic writes, concurrent readers, restart and crash recovery.
- Test migration from an earlier schema version.
- Test backup/restore and corruption detection.
- Measure read/write performance with representative data.
- Verify ephemeral task records do not leak into durable stores.

### 4.4 Epistemic/contradiction spike
- Represent positive, negative, both and neither evidence states.
- Test conflicting claims without explosion.
- Retract one premise and identify affected conclusions.
- Verify source provenance and version history.
- Test stale evidence and temporal conflict.

### 4.5 Memory lifecycle spike
- Allocate task-scoped state.
- Test explicit expiry and task termination.
- Crash the process and verify cleanup on restart.
- Test persistence denial by default.
- Test narrowly scoped opt-in retention, revocation and deletion.
- Verify derived caches/indexes are removed.

### 4.6 NPB sandbox spike (separate experiment)
- No model is required for Phase A.
- Test a minimal process/container sandbox with network, credentials, arbitrary filesystem, process spawning and privileged IPC denied.
- Use a dummy perception producer first.
- Test bounded input/output and malformed messages.
- Verify the core operates with NPB disabled.
- Do not admit real model weights until the sandbox and manifest review pass.

### 4.7 Spike decision
- Publish source, commands, raw results and interpretation.
- Separate measured facts from estimates.
- Record accepted/rejected/deferred options.
- Update ADRs and specifications if evidence changes assumptions.
- Delete throwaway artifacts from the supported product path; preserve reproducibility instructions and reports.

**Deliverables:** spike reports, dependency decision, reproducible benchmark fixtures and updated architecture decisions.

**Exit criteria:** each selected Phase A technology has passed its feasibility criteria; unresolved risks have mitigations or explicit deferrals.

## 7. Phase 5 — Phase A: deterministic symbolic foundation

**Goal:** Implement the smallest meaningful cognitive loop with the NPB disabled.

### 5.1 Workspace and engineering baseline
- Create the supported workspace only after Phase 4 selection.
- Pin toolchain and dependencies.
- Add formatting, linting, unit/integration tests and CI.
- Define error taxonomy and structured diagnostics.
- Add reproducible build metadata and dependency audit.
- Keep privileged OS APIs out of the core.

### 5.2 Typed domain model
- Stable typed identifiers.
- Entity, claim, relation and source records.
- Evidence status and temporal metadata.
- Versioning and explicit retraction.
- Serialization and canonicalization where required.
- Strict validation at every trust boundary.

### 5.3 Provenance ledger
- Record source, acquisition method, timestamp and digest.
- Link claims to source observations.
- Link derived claims to premises and rule version.
- Preserve corrections as new versions/events.
- Make provenance queryable and exportable.

### 5.4 Bounded inference
- Implement one selected rule-evaluation path.
- Enforce declared semantics and resource limits.
- Make ordering/tie-breaking deterministic.
- Emit a derivation trace for every derived result.
- Return unknown/indeterminate on timeout or unsupported semantics.

### 5.5 Contradiction and revision
- Preserve opposing claims.
- Do not overwrite a claim merely because a newer claim arrives.
- Represent both/neither support explicitly.
- Invalidate dependent derivations after premise changes.
- Recompute deterministically or mark unresolved.

### 5.6 Task memory
- Implement working/task-local context.
- Set explicit expiry and cleanup.
- Default to no cross-session restoration.
- Keep audit records separate.
- Defer durable semantic/episodic retention until persistence gate implementation.

### 5.7 Vertical-slice interface
- Accept structured requests.
- Query explicit facts.
- Run one bounded inference.
- Return answer plus premises/trace/uncertainty.
- Ask for clarification or abstain when unsupported.
- Record task-local event.
- Run entirely offline with no neural dependency.

### 5.8 Phase A acceptance
Run and publish all A-001 through A-010 tests in `docs/PHASE_A_FOUNDATION.md`, plus property/fuzz tests for parsing, state transitions and deterministic replay.

**Deliverables:** working local core, typed facts/claims, provenance, one rule engine, deterministic trace, contradiction handling, task-memory cleanup, CLI/structured interface and test report.

**Exit criteria:** Phase A tests pass on a clean checkout; same canonical inputs produce the declared deterministic output; no NPB or model inference is required; no unresolved critical security issue remains.

## 8. Phase 6 — Knowledge and memory foundation

**Goal:** Expand from a demonstrator to a reliable explicit knowledge system.

### 6.1 Knowledge model expansion
- Add typed concepts, events, procedures and relations only when use cases justify them.
- Define identity resolution and duplicate handling.
- Add temporal and source validity.
- Add sensitivity and access classifications.
- Add query/index strategy with explicit non-learned algorithms.
- Add schema versioning and migration tests.

### 6.2 Evidence and provenance
- Source authenticity and content integrity remain separate.
- Preserve raw evidence according to privacy/retention policy.
- Add corroboration/adjudication policies by domain.
- Track source quality and known limitations.
- Track claim dependencies and derivation versions.
- Make retraction propagate to dependent conclusions.

### 6.3 Memory categories
- Working memory: active task only.
- Episodic memory: task/action events; durable retention opt-in.
- Semantic memory: explicit approved facts; durable retention opt-in.
- Procedural memory: reviewed procedures; durable retention opt-in.
- Prospective memory: reminders/obligations with explicit scheduling and persistence policy.
- Autobiographical/project memory: only user-approved durable records.

### 6.4 Persistence gate
- Define principal, exact records, purpose, retention and expiry.
- Require user authorization through trusted interface.
- Store grant evidence separately from cognitive records.
- Support revocation and deletion.
- Ensure revocation stops future access and triggers deletion/expiry workflow.
- Keep safety audit storage separately governed.

### 6.5 Data operations
- Transactional updates.
- Backup/restore.
- Schema migration.
- Integrity verification.
- Export and deletion.
- Crash recovery.
- Storage quota and compaction.
- No hidden remote sync.

**Deliverables:** versioned knowledge store, memory lifecycle service, provenance query API, persistence authorization and migration/backup suite.

**Exit criteria:** knowledge survives restart; ephemeral memory does not; opt-in persistence is scoped and revocable; retraction and migration tests pass.

## 9. Phase 7 — Reasoning and planning expansion

**Goal:** Add reasoning capabilities one at a time with precise semantics and evidence.

### 7.1 Rule reasoning
- Expand rule vocabulary only with tests.
- Define negation/stratification.
- Define recursion and termination.
- Add explanation/provenance queries.
- Add incremental recomputation only after correctness is demonstrated.

### 7.2 Constraint solving
- Add SAT/SMT or constraint programming only for concrete use cases.
- Define supported theories and solver versions.
- Bound CPU, memory and time.
- Preserve solver status and proof artifacts.
- Treat UNKNOWN and timeout as indeterminate.

### 7.3 Search and graph algorithms
- Define graph model and edge semantics.
- Select algorithms by task class.
- Bound branching factor, depth and memory.
- Define heuristic admissibility where optimality is claimed.
- Preserve path/decision traces.

### 7.4 Abduction and hypothesis generation
- Generate candidate explanations, not facts.
- Record assumptions and missing evidence.
- Rank only with declared scoring semantics.
- Require evidence/adjudication before knowledge promotion.

### 7.5 Temporal, spatial and causal reasoning
- Define event time versus ingestion time.
- Handle uncertain clocks and stale observations.
- Model spatial coordinate systems and units.
- Require causal assumptions and intervention semantics.
- Never infer causality from correlation alone.

### 7.6 Planning
- Define states, goals, actions, preconditions and effects.
- Define resource costs and deadlines.
- Add plan validation and conflict detection.
- Add deterministic tie-breaking.
- Simulate plans before execution.
- Verify postconditions after any action.

**Deliverables:** separately versioned reasoning engines, conformance suites, benchmarks and updated capability matrix.

**Exit criteria:** each engine has a declared supported fragment, reproducible tests, resource limits and correct failure semantics. No unsupported general-reasoning claims.

## 10. Phase 8 — Interaction and response generation

**Goal:** Provide usable interaction without silently introducing neural intent interpretation or response generation.

### 8.1 Structured interface
- Define command grammar and typed request model.
- Validate parameters and permissions.
- Provide help/discovery and error messages.
- Support CLI and local API.
- Keep the first interface scriptable and testable.

### 8.2 Bounded natural language
- Select a small grammar and lexical resource.
- Parse into typed intents/entities/constraints.
- Track dialogue state explicitly.
- Ask clarification when parse confidence is not principled or multiple interpretations remain.
- Preserve unknown terms rather than inventing semantics.
- Add multilingual support only with separate grammar and test data per language.

### 8.3 Response generation
- Generate from verified result structures and templates.
- Cite source/derivation identifiers where useful.
- State uncertainty and unsupported areas.
- Separate facts, inferences, hypotheses and recommendations.
- Do not claim free-form fluency equivalent to an LLM.

### 8.4 User interface
- Build a local interface after API and task semantics stabilize.
- Display provenance, confidence/evidence state and permission requests.
- Provide memory/retention controls.
- Provide action previews and audit history.
- Ensure accessibility and keyboard operation.

**Deliverables:** stable local CLI/API and bounded interaction layer; optional UI.

**Exit criteria:** supported commands are correctly parsed, ambiguous inputs are clarified, unsupported requests are honestly rejected and external text cannot override policy.

## 11. Phase 9 — Optional Neural Perception Boundary

**Goal:** Add frozen model inference only if classical/structured acquisition cannot satisfy a justified perception requirement.

This phase is optional and must not block the symbolic core.

### 9.1 Admission
- Select one modality and one bounded task.
- Compare classical OCR/signal processing/structured parsers first.
- Review model publisher, license, provenance and known limitations.
- Pin immutable model and processor artifacts by digest.
- Pin runtime, backend, precision, quantization and hardware profile.
- Verify no training/fine-tuning/update path is shipped.
- Record the complete dependency graph and SBOM.

### 9.2 Process isolation
- Separate OS process/security domain.
- Deny network, credentials, arbitrary filesystem, process spawning, tools, shell, memory, policy and action broker.
- Provide only task input and bounded output channel.
- Apply CPU, RAM, GPU, time and output limits.
- Verify isolation using negative access tests.
- Make NPB disable/uninstall independent of the core.

### 9.3 Observation contract
- Use JSON Schema 2020-12 for structural shape.
- Apply semantic validation for digest binding, candidate ID uniqueness, typed references, strict JSON parsing, numeric bounds and gateway-stamped authority/retention.
- Use RFC 8785 JCS and SHA-256 as specified.
- Separate integrity, authenticity and epistemic support.
- Never promote a candidate automatically based on a model score.

### 9.4 Perception evaluation
- Create representative labelled test data with documented rights.
- Measure task accuracy, precision/recall, false positives/negatives and calibration only where statistically justified.
- Test adversarial and ambiguous inputs.
- Measure repeatability per pinned hardware/runtime profile.
- Measure latency, memory, energy and failure rate.
- Compare with non-neural baseline.
- Define abstention threshold and unsupported input behavior.

### 9.5 Failure handling
- NPB unavailable, timeout or invalid output yields unavailable/unknown.
- No hosted fallback.
- No partial envelope admission.
- No memory persistence or policy change from model output.
- Symbolic core continues with NPB disabled.

**Deliverables:** isolated NPB package, manifest, semantic validator, evaluation report and independent security review.

**Exit criteria:** every HEL-PER requirement passes; model/runtime artifacts are pinned; isolation is evidenced; the core works without NPB; no unresolved high-severity finding remains.

## 12. Phase 10 — Safe planning and action execution

**Goal:** Convert plans into bounded, authorized and verifiable operations.

### 10.1 Independent action broker
- Separate privileged broker from cognitive core.
- Define typed capability descriptors.
- Bind authorization to exact target, operation, parameters, context, expiry and principal.
- Enforce allowlists, quotas, timeouts and revocation.
- Reject unknown or stale device state.
- Prevent the reasoning engine from granting itself authority.

### 10.2 Mock execution
- Define adapter protocol.
- Build mock devices and deterministic simulators.
- Test success, refusal, timeout, malformed response, partial completion and disconnect.
- Verify postconditions independently.
- Record action lifecycle in separate audit store.

### 10.3 Authorization UX
- Preview operation, target and arguments.
- Classify risk and reversibility.
- Require per-action approval for consequential operations.
- Do not reuse approval after target/argument/context changes.
- Provide cancellation and emergency stop.

### 10.4 Recovery
- Define compensating action where safe.
- Represent unknown postcondition as uncertain, not success.
- Resume only after re-inspecting state and revalidating authority.
- Preserve audit trail across restart.

**Deliverables:** action broker, mock adapter SDK, authorization interface, audit records and fault-injection suite.

**Exit criteria:** unauthorized operations are rejected; all action states are explicit; failure/recovery is tested; no real device is required for CI.

## 13. Phase 11 — Hardware integration

**Goal:** Add real devices in a risk-ordered and reversible sequence.

### 11.1 Inventory
- Read-only discovery first.
- Record device identity, driver/firmware and capabilities.
- Distinguish detected from authenticated devices.
- Do not infer control authority from presence.

### 11.2 Adapter development
- One device class per feature branch.
- Declare operations, parameter ranges, timeouts and postconditions.
- Use vendor APIs and OS interfaces rather than arbitrary register access.
- Review licenses and driver provenance.
- Add mock and conformance tests before hardware tests.

### 11.3 Hardware-in-the-loop
- Start with harmless read-only telemetry.
- Then low-impact reversible actions.
- Test disconnects, malformed responses, duplicate commands, timing and partial execution.
- Require physical emergency stop where relevant.
- Keep hazardous and safety-critical operations unsupported until separate risk review and qualified test environment exist.

**Deliverables:** device inventory, adapters, HIL reports and per-device capability policy.

**Exit criteria:** each supported device has reproducible conformance and recovery evidence; no adapter bypasses OS/device safety controls.

## 14. Phase 12 — Local productization and deployment

**Goal:** Make the validated framework installable, recoverable and maintainable on the user's device.

### 12.1 Supported platform declaration
- Choose host OS after hardware and service-integration tests.
- Declare OS version, CPU architecture, minimum RAM/storage and optional accelerator support.
- Test on a clean machine/profile.
- Document offline behavior.

### 12.2 Packaging
- Package unprivileged core separately from optional NPB and privileged device broker.
- Pin runtime/dependencies.
- Generate SBOM and checksums/signatures.
- Keep secrets out of package and logs.
- Use platform-native service management only where required.

### 12.3 Configuration and data
- Separate binaries, config, ephemeral state, durable knowledge, audit and backups.
- Enforce permissions.
- Provide user-visible memory/retention controls.
- Provide export, backup and delete.
- Document key recovery and limitations.

### 12.4 Updates
- Version binary, schemas and database.
- Test forward migration and rollback.
- Backup before migration.
- Apply atomically where possible.
- Run health/self-tests after update.
- Restore on failure.
- Never silently update perception weights or inference configuration.

### 12.5 Operations
- Health/status CLI.
- Resource usage and diagnostic reports.
- Redacted logs.
- Permission/capability inspection.
- Audit viewer.
- Shutdown and emergency stop.
- Uninstall and data-retention controls.

**Deliverables:** local package, install/upgrade/rollback/uninstall procedures, backup/restore test report, release notes and SBOM.

**Exit criteria:** clean install, normal use, offline core, restart, backup/restore, upgrade, failed-update rollback and uninstall pass on the declared host profile.

## 15. Phase 13 — Future operating-system ecosystem decision

**Goal:** Decide with evidence whether Helios needs deeper OS integration, a dedicated distribution, a microkernel or a custom kernel.

### 13.1 Evaluate existing host integration first
- Identify unmet requirements.
- Measure permission, isolation, latency and driver limitations.
- Assess maintenance burden and update risk.
- Compare user-mode broker/service options.

### 13.2 Distribution option
- Evaluate a customized existing Linux distribution.
- Define boot, update, recovery, package and hardware support.
- Keep upstream security updates maintainable.
- Preserve compatibility with existing applications and drivers.

### 13.3 Microkernel option
- Evaluate IPC, capability model, driver isolation, supported hardware and verification scope.
- Distinguish verified kernel configurations from the complete system.
- Estimate driver and application porting costs.

### 13.4 Custom kernel option
Only proceed if measured requirements cannot be met by existing kernels. Require a separate project specification, threat model, boot/recovery strategy, driver plan, conformance suite and long-term maintenance budget.

**Deliverables:** comparative architecture report and explicit go/no-go decision.

**Exit criteria:** decision is justified by measured unmet needs, not aesthetic preference or ambition.

## 16. Cross-phase engineering requirements

Every phase must maintain:

### 16.1 Requirements traceability
`Requirement → ADR/specification → code module → test → CI evidence → validation report → release note`

### 16.2 Quality gates
- Format and lint.
- Static analysis.
- Unit, property and fuzz tests.
- Contract and integration tests.
- Security and privacy tests.
- Dependency/license/SBOM review.
- Performance/resource tests where relevant.
- Documentation and link validation.
- Clean build and reproducibility checks.

### 16.3 Change reconciliation
When a new feature conflicts with an existing feature or spec:
- stop integration;
- reproduce and classify the conflict;
- identify authoritative requirement/decision;
- research alternatives;
- record ADR and compatibility impact;
- update spec/schema/tests/migration docs;
- implement the approved resolution;
- add regression tests;
- validate all affected components;
- update README, STATUS and CHANGELOG;
- merge only after the integration gate.

The detailed procedure is in `docs/DEVELOPMENT_LIFECYCLE.md`.

### 16.4 Evidence and milestone reports
Every phase report includes:
- scope and exclusions;
- requirements covered;
- decisions and sources;
- code/artifacts;
- exact test commands and results;
- CI links and commit SHA;
- security/safety findings;
- benchmark environment and results;
- limitations and residual risks;
- next dependencies.

## 17. Immediate execution queue

The next work should proceed in this order:

1. PR #117 has been merged into `main` as `0015a36dc8169f2cf35f34f55bf00b7fee4a88d8`; its two schema review findings were addressed with explicit semantic-validation requirements.
2. Verify the protected-main required-check configuration manually. The merge API accepted PR #117 despite an earlier `mergeable_state=blocked` report; do not assume the stale `check`, `test`, `clippy`, `fmt` contexts were corrected.
3. Six focused research/spike branches have been created from the merged `main` baseline: first-domain fixtures, Rust core feasibility, Datalog comparison, storage/provenance, ephemeral-memory lifecycle and NPB sandbox feasibility.
4. Start with the first-domain and acceptance-fixture research. Do not run all spikes in parallel before shared fixtures and domain semantics are stable.
5. Run Rust, Datalog and storage/provenance comparisons against the same bounded fixture set.
6. Run the memory lifecycle spike independently against the approved ephemeral-by-default policy.
7. Keep NPB sandbox feasibility optional and isolated; do not make it a Phase A dependency.
8. Review experimental results, record ADRs, update the master specification and freeze Phase A contracts.
9. Begin the Phase A vertical slice on a new feature branch from current `main`; merge small validated increments.

## 18. Definition of project completion

The full Helios vision is not one release gate. Each capability is independently scoped and evidenced. Helios must not be described as generally intelligent, fully autonomous, secure, formally verified or production-ready without evidence appropriate to those claims.

The initial success criterion is narrower and meaningful: a local, inspectable, deterministic symbolic system that ingests explicit facts with provenance, answers a bounded query through a reproducible derivation, handles contradiction and uncertainty honestly, expires task memory by default, and cannot execute privileged actions without independent authorization.
