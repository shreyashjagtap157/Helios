# Spike: Datalog Engine Comparison

**Type:** Comparative reasoning-engine experiment  
**Status:** Not started. No engine is selected yet.

## Question

Which single bounded rule-evaluation engine best supports Phase A's typed facts, deterministic results, derivation provenance, contradiction representation and resource limits?

## Candidates

- Soufflé Datalog.
- One suitable Rust-native or embeddable Datalog/rule engine selected after source and license review.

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
