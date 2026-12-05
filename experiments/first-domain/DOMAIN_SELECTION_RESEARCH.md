# First-Domain Selection Research

**State:** Research proposal; owner approval required before this domain becomes the approved Phase A use case.  
**Authority:** Non-normative experiment output. The master specification and Phase A contract remain authoritative.  
**Implementation status:** No runtime code, parser, repository crawler, database or production workspace is created by this experiment.

## 1. Decision to make

Select one narrow, useful domain for Phase A that tests the symbolic foundation without requiring general natural-language understanding, a neural model, planning, autonomous actions or hardware access.

The candidate must make it possible to verify:

- typed entities and relations;
- explicit source provenance;
- deterministic rule evaluation and derivation traces;
- support and refutation coexisting without silent overwrite;
- unknown results where evidence is absent;
- premise retraction and dependent-conclusion invalidation;
- task-scoped state cleanup and reproducible replay.

## 2. Evaluation method

The following five criteria use a qualitative 1–5 scale. Scores are design estimates based on the repository's current Phase A boundary and the feasibility of writing independent synthetic oracles. They are not benchmark results or measurements.

| Criterion | Weight | Meaning |
|---|---:|---|
| Independent acceptance oracle | 25% | Can expected answers be checked independently of the implementation? |
| Epistemic/provenance coverage | 25% | Does the domain naturally exercise sources, conflict, uncertainty, derivation and retraction? |
| Boundedness | 20% | Can one small deterministic rule path solve the initial tasks without broad NLP, planning or external services? |
| Practical usefulness | 15% | Does the domain provide meaningful value to a local-first personal technical assistant? |
| Safety and data accessibility | 15% | Can it begin offline with synthetic/read-only data and no privileged actions or sensitive source material? |

### Candidate comparison

| Candidate | Oracle | Epistemic coverage | Boundedness | Utility | Safety/data | Weighted result |
|---|---:|---:|---:|---:|---:|---:|
| Structured software-project dependency knowledge | 5 | 5 | 4 | 5 | 5 | **4.80 / 5** |
| Read-only local device inventory and capability facts | 5 | 4 | 4 | 4 | 4 | **4.25 / 5** |
| Structured task/project planning | 4 | 3 | 2 | 4 | 3 | **3.20 / 5** |
| Open-ended bounded engineering knowledge | 2 | 4 | 2 | 3 | 3 | **2.80 / 5** |

### Representative tasks considered

| Candidate | Representative tasks (3–5) |
|---|---|
| Structured software-project dependency knowledge | (1) List all direct and transitive dependencies of a project. (2) Return the explicit claim path supporting a dependency. (3) Preserve opposing source assertions for the same edge. (4) Keep a superseded snapshot queryable without counting it as current evidence. (5) Retract one dependency premise and invalidate dependent paths. |
| Read-only device inventory and capability facts | (1) Report typed CPU, memory, architecture and OS facts with source IDs. (2) Derive one bounded capability from explicit prerequisite facts. (3) Retain conflicting firmware/OS observations. (4) Distinguish absent driver evidence from a known unsupported capability. (5) Keep an older inventory snapshot available for historical comparison. |
| Structured task/project planning | (1) Determine whether a task's explicit prerequisites are satisfied. (2) Distinguish blocked tasks from tasks with unknown prerequisites. (3) Preserve conflicting completion claims from separate sources. (4) Recompute readiness after a prerequisite claim is retracted. (5) Detect a dependency cycle. The final item and any scheduling/ordering behavior risk crossing the Phase A boundary. |
| Open-ended bounded engineering knowledge | (1) Evaluate compatibility against a finite set of typed constraints. (2) Show which explicit rules support a compatibility result. (3) Retain conflicting component specifications. (4) Treat missing operating conditions or ratings as unknown. (5) Preserve superseded source revisions. Independent real-world oracles and safety applicability are harder to establish. |

### Evidence and trade-offs

**Structured software-project dependency knowledge** is the strongest first candidate. A finite dependency graph has an independently computable transitive-closure oracle. Each edge can carry explicit source and revision provenance. Conflicting assertions can be retained as separate support/refutation evidence. Retracting one premise provides a clear test that dependent derivations are invalidated. Its scope can remain a single recursive relation and a structured query path.

Its main risk is scope expansion: automatic repository crawling, arbitrary manifest parsing, package-manager semantics, version solving, build execution and project planning would turn a small symbolic proof into several separate systems. Those are excluded from the first slice. Phase A receives already-structured facts; deterministic ingestion adapters can be evaluated later.

**Read-only device inventory** is also highly testable and may be a good later demonstrator. It is narrower in relational reasoning and can drift toward live device discovery, OS integration or privileged operations. Keep it read-only and separate from the initial proof unless owner priorities favor it.

**Task/project planning** has obvious personal utility, but planning and dependency scheduling are explicitly beyond Phase A. A first slice could accidentally implement a planner rather than prove the typed-fact/provenance foundation.

**Open-ended engineering knowledge** offers richer semantics but weaker gold oracles, more disputed domain assumptions and a greater temptation to depend on natural-language interpretation. It is better suited to a later expansion after evidence and uncertainty semantics are stable.

## 3. Proposed first domain

**Recommendation:** structured software-project dependency knowledge, limited to explicit dependency relationships among named projects/components.

A representative question is: *Which components are reachable as dependencies of this project, and what source-backed path supports each result?*

The initial domain should support only:

1. Recording a structured direct-dependency claim with a unique claim ID and source reference.
2. Evaluating positive transitive dependency closure using one bounded recursive rule.
3. Returning each derived relationship with its premise chain.
4. Retaining support and refutation for the same proposition; report the combined epistemic state as both, not as a silently chosen winner.
5. Reporting neither/unknown when no positive or negative evidence exists. Absence is not refutation.
6. Retracting a premise and invalidating derived results that depended on it.
7. Replaying the same task fixture with canonical deterministic output.

The attached fixture is synthetic. It is not extracted from a real repository and does not establish any product-manager, package-manager or programming-language semantics.

## 4. Explicit exclusions

The first domain does **not** include:

- crawling or indexing arbitrary local or remote repositories;
- parsing free-form source code, README files, issues or conversations;
- package-manager compatibility or version resolution;
- task scheduling, planning, prioritization or project management;
- executing builds, shell commands, package installation or deployment;
- modifying repositories, files, devices or operating-system state;
- network access, external AI APIs, embeddings or neural inference;
- mandatory NPB integration;
- automatic cross-task memory retention.

Structured fact entry and fixture replay are sufficient to test the Phase A core. Later ingestion work must have its own requirements, security boundaries and acceptance criteria.

## 5. Fixture semantics and limits

The fixture at `dependency-graph-v0.json` defines a small directed graph. Its positive reachability results are the graph's independently calculable paths of length one or more. Each result identifies the explicit claim IDs that form its path. The active positive dependency graph must pass a deterministic directed-acyclic-graph (DAG) admission check before recursive closure; cycle or self-edge snapshots are rejected with no reachability results.

One direct-dependency proposition has both a supporting and a refuting claim. The fixture expects these evidence channels to coexist and the proposition to be reported as **both**. A separate unasserted proposition is **neither**. The fixture does not use closed-world negation and does not infer refutation from missing data.

The retraction scenario removes one intermediate support claim. Its downstream reachability paths must disappear; unaffected direct relationships remain. This is a fixture-level expected behavior, not a complete production belief-revision contract.

The negative evidence for the contradictory direct edge is deliberately not propagated through transitive closure in this v0 fixture. A general rule for propagating negative evidence through arbitrary recursive relations is an open semantic design problem and must not be inferred from this experiment.

Stale evidence is represented using a superseded snapshot rather than an implicit timestamp threshold. The old claim remains queryable in its original snapshot, but it does not count as current support in the current snapshot. This is a proposed fixture behavior only; it does not settle production temporal-validity or source-precedence semantics.

The fixture's DAG constraint is specific to this software-dependency demonstration and must not be elevated into a global Helios knowledge-graph rule. A negative case adds a cycle and expects admission rejection before inference.

The fixture also does not decide source-authority ranking, wall-clock expiry/freshness thresholds, confidence scoring, probabilistic semantics, durable storage or cryptographic provenance. Snapshot supersession is explicit input metadata, not a clock-derived rule. Those broader behaviors require separate normative contracts.

## 6. Phase A acceptance mapping

| Phase A test | Fixture contribution |
|---|---|
| A-001, repeat replay | Fixed graph and expected canonical result/trace |
| A-002, input-order invariance | Same claims can be supplied in shuffled order |
| A-003, duplicate input | Duplicate-claim behavior must be selected and tested; proposed behavior is idempotency for byte-identical claim identity/payload and rejection for same ID with changed payload |
| A-004, opposing evidence | Both support and refutation for the project-to-legacy-component proposition |
| A-005, premise retraction | Removing the project-to-authentication-to-common premise invalidates dependent paths |
| A-006, resource bound | Requires a separate generated stress fixture; this tiny fixture is not evidence of resource-bound behavior |
| A-007/A-008, task lifecycle | Replay the fixture in a task scope, end the task and verify absence after restart without a persistence grant |
| A-009, NPB disabled | The fixture must pass with no NPB process or model present |
| A-010, invalid input | Add schema/semantic negative fixtures; the baseline fixture alone does not cover malformed-input handling |

## 7. Recommendation and approval gate

Proceed with this candidate as the **preferred Phase A fixture domain**, subject to owner approval. Do not treat the weighted score as an approved project decision.

Before approval:
- confirm that software-project dependency knowledge is the desired first personal-use problem;
- review whether the graph-closure semantics and the explicit both/neither cases match the intended knowledge model;
- confirm that Phase A should remain structured-input-only.

After approval, freeze a versioned fixture contract, map its fields to stable requirement IDs, add complete malformed/duplicate/resource-bound variants, and use the same approved fixtures in Rust and rule-engine comparison spikes. No production workspace should be created before the technology and contract gates pass.

## 8. Current conclusion

**Research result:** one candidate is recommended; no candidate has been owner-approved.  
**Implementation result:** none.  
**Validation result:** fixture and its expected graph closure are review artifacts; they are not runtime test evidence.  
**Next dependency:** owner approval of the domain and fixture semantics, followed by a narrow fixture-contract specification.
