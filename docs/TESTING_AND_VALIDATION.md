# Testing and Validation Strategy

**Scope:** All Helios specifications, libraries, services, adapters, local packages and future operating-environment components.

## 1. Evidence model

Every test is linked to one or more requirement IDs and records:
- Test ID, purpose and requirement mapping.
- Preconditions, fixture/input and expected invariant.
- Environment, platform, dependency versions and configuration.
- Exact command or automated workflow.
- Actual result, logs/artifacts and timestamp.
- Determinism/repeatability expectations.
- Whether it is unit, integration, security, performance or acceptance evidence.

Use distinct outcomes: PASS, FAIL, BLOCKED, SKIPPED, INCONCLUSIVE and NOT APPLICABLE. A skipped or blocked test is never a pass.

## 2. Test layers

### 2.1 Static repository and specification checks
- Required files and valid links.
- Unique requirement and decision identifiers.
- Normative vocabulary and document hierarchy.
- Schema syntax and meta-schema validation.
- Cross-document consistency checks.
- Dependency/license/SBOM policy checks.
- Secret and prohibited artifact scanning.

### 2.2 Unit tests
- Pure parsing, type validation, rule evaluation and state transitions.
- Boundary values and malformed input.
- Error and timeout propagation.
- Deterministic ordering and canonical serialization.
- Memory lifecycle and authorization policy primitives.

### 2.3 Property-based and model-based tests
- Generate valid/invalid records and action plans.
- Verify invariants across random operation sequences.
- Compare implementation state transitions with a small reference model.
- Verify idempotency, version monotonicity and retraction dependency closure.
- Shrink failing cases to minimal reproductions.

### 2.4 Fuzzing
- JSON and structured-command parsers.
- Schema/semantic admission.
- File and document parsers.
- IPC protocols and device adapter responses.
- Database migrations and recovery inputs.
- Ensure fuzz targets are bounded and do not access real hardware or personal data.

### 2.5 Contract and compatibility tests
- Producer/consumer agreement for every serialized contract.
- Schema version negotiation and rejection of unsupported versions.
- Unknown-field policy.
- Canonicalization test vectors and digest verification.
- Backward/forward compatibility and migration fixtures.
- Explicit negative tests for cross-field invariants.

### 2.6 Integration tests
- Knowledge store + provenance + reasoning engine.
- Task memory + cleanup + restart.
- Executive + planner + policy broker using mocks.
- NPB gateway + schema/semantic validator + symbolic admission.
- Device broker + simulated adapter + postcondition verifier.
- Backup/restore and upgrade/rollback.

### 2.7 Determinism and replay tests
- Replay identical canonical inputs, state, rules and engine versions.
- Vary input insertion order and verify canonical output invariance.
- Record nondeterministic external inputs separately.
- Distinguish symbolic-core determinism from neural perception repeatability.
- Compare full derivation traces, not only final answer strings.

### 2.8 Security and privacy tests
- Unauthorized memory, filesystem, network, IPC, credential and device access.
- Privilege escalation and capability confusion.
- External content attempting to override trusted policy.
- NPB isolation and output authority.
- Memory leakage across tasks/sessions.
- Persistence grant scope, expiry, revocation and deletion.
- Audit-store separation and tamper detection.
- Plugin sandbox escapes and malformed messages.
- Secret leakage in logs, crash reports and support bundles.

### 2.9 Fault-injection and recovery tests
- Process crash at each persistence boundary.
- Power loss simulation where feasible.
- Disk full, read-only filesystem and corrupted records.
- Solver timeout, cancellation and resource exhaustion.
- NPB unavailable, malformed or slow.
- Device disconnect, partial action, stale telemetry and unknown postcondition.
- Clock drift, missing clock and invalid timestamps.
- Interrupted migration and failed rollback.

### 2.10 Performance and resource tests
- Latency percentiles, throughput, CPU, memory, disk, I/O and energy where measurable.
- Cold-start and steady-state measurements.
- Dataset size, rule count, graph size and task complexity scaling.
- Memory growth and cleanup under long-running workloads.
- Scheduler and tracing overhead.
- Performance budgets must be tied to a declared hardware profile.

## 3. Helios-specific acceptance suites

### Symbolic core
- Same canonical state/rules/input yields reproducible result and trace within declared profile.
- Input order does not change logically equivalent output.
- Every derived claim links to premises and engine/rule version.
- Contradictions coexist; no silent overwrite or explosion.
- Premise retraction invalidates dependent conclusions.
- Timeout/resource exhaustion yields UNKNOWN/INDETERMINATE.

### Knowledge and memory
- Provenance survives serialization and migration.
- Task end expires cognitive memory by default.
- Restart without persistence grant restores no cognitive task memory.
- Scoped grants persist only selected records and expire/revoke as specified.
- Derived indexes/caches are included in deletion and expiry.
- Safety/action audit is not silently loaded into cognitive context.

### Perception boundary
- Schema and semantic validation reject malformed envelopes.
- `content_ref` digest equals `raw_input_sha256`.
- Candidate IDs are unique and all references resolve to one compatible candidate.
- Duplicate JSON keys, invalid Unicode and non-finite numbers are rejected.
- NPB cannot reach memory, rules, executive, tools, credentials, network or action broker.
- NPB output cannot set trust, policy, retention or authorization.
- A valid digest is never treated as truth or source authenticity.
- NPB outage leaves the symbolic core operational.

### Planning and action
- Plans declare preconditions, effects, resource bounds and postconditions.
- No consequential action occurs without an exact authorization binding.
- Authorization cannot be reused for changed target/arguments/context.
- Unknown device state blocks consequential operations.
- Partial execution and failed postconditions are represented honestly.
- Emergency stop and manual override paths work in simulation and hardware-in-loop tests.

## 4. Test environments

- Developer workstation: fast unit/static checks.
- Clean CI runner: reproducible build/test from fresh checkout.
- Isolated integration environment: local databases, mock services and simulated devices.
- Security environment: sandbox and adversarial test harness.
- Target device: resource, platform and hardware integration validation.
- Release rehearsal: clean install, upgrade, rollback, backup and restore.

No CI job should require access to real devices, user secrets or production personal data.

## 5. Acceptance and release gates

A phase exits only when:
1. All mandatory tests for that phase have PASS outcomes.
2. Failures and exceptions are resolved or explicitly accepted with rationale.
3. CI passes on the exact candidate commit.
4. Required performance and security thresholds are met.
5. Documentation and traceability are current.
6. A reproducible evidence bundle is attached to the milestone/PR.
7. The owner accepts residual risks and scope.

A green test suite establishes only the behaviors it actually covers. It does not establish general intelligence, formal verification, security certification or production readiness.
