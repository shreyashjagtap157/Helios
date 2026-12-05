# Spike: Datalog Engine Comparison

**Type:** Comparative reasoning-engine experiment  
**Status:** Official-source pre-screen complete; head-to-head prototype and benchmark not started. No engine is selected.

See `PRELIMINARY_RESEARCH.md` for the dated source pre-screen, candidate comparison, open questions and detailed measurement protocol. The current comparison pair is Soufflé 2.5 vs Ascent 0.8.1; the proposed fixture is not approved yet.

## Question

Which single bounded rule-evaluation engine best supports Phase A's typed facts, deterministic results, derivation provenance, contradiction representation and resource limits?

## Candidates

- Soufflé Datalog.
- Ascent 0.8.1 as the provisional Rust-native comparison candidate, subject to current source/license/feature review. This is not an adoption decision.

Do not compare an unbounded list. Select a candidate only after checking current maintenance, platform support, license and API.

## Shared fixture

Use the approved first-domain fixture. The fixture must include:
- base facts with source IDs;
- at least one recursive relation if supported;
- rule-derived facts;
- opposing evidence;
- duplicate input facts;
- premise retraction/dependent conclusion invalidation;
- invalid and unsupported rules;
- timeout/resource budget case.

## Evaluation

- Semantic fit and supported fragment.
- Stratification/negation and recursion behavior.
- Deterministic result ordering and replay.
- Provenance/derivation trace availability.
- Incremental update and retraction support.
- Runtime, memory and scaling.
- Embedding/API/FFI cost.
- Build, packaging, offline use and license.

## Deliverables

Same-fixture benchmark harness, source/version/feature manifests, result tables, limitations and one ADR recommendation.

## Exit criteria

One candidate is selected or both are rejected/deferred with evidence. The supported Phase A architecture contains one inference path only. Do not merge both engines or experimental adapters into the product.
