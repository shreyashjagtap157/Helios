# Spike: Rust Core Feasibility

**Type:** Disposable technology spike  
**Status:** Not started. Rust remains a candidate, not an approved implementation choice.

## Question

Can a small Rust-based symbolic core meet Helios's memory-safety, determinism, offline build, target-platform and resource requirements without imposing excessive dependency or interoperability costs?

## Scope

- Minimal typed identifiers and fact/claim/source records.
- Strict serialization/deserialization.
- Deterministic sorting and canonical output for the selected fixture.
- Error taxonomy for invalid, unsupported, timeout and resource-exhausted states.
- Unit/property tests for data invariants.
- Build and run on the declared host OS.
- Dependency tree, feature flags, licenses and SBOM inspection.

## Exclusions

No production workspace, NPB, model runtime, database commitment, hardware access, privileged service or general reasoning engine.

## Measurements

- Toolchain/platform compatibility.
- Clean offline build feasibility.
- Binary size, startup time, idle/peak memory and CPU on recorded hardware.
- Dependency count, transitive risk and license status.
- Test ergonomics, serialization support and deterministic behavior.
- Interoperability needs for a future UI and local database.

## Deliverables

Reproducible minimal prototype, exact toolchain/dependency manifest, commands, measurements, limitations and ADR recommendation.

## Exit criteria

The same fixture produces the same canonical output; clean build and tests pass; dependencies are reviewed; performance/resource measurements are recorded; Rust is recommended, rejected or deferred with evidence. Prototype code is not production code.
