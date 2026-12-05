# Helios Continuation Handoff

**Prepared:** 2026-12-05  
**Repository:** https://github.com/shreyashjagtap157/Helios  
**Stable authority:** `main`  
**Stable baseline at preparation:** `6f3585f86012e4037cc531a733851b696de7980a`  
**Purpose:** Resume work in a later ChatGPT conversation without relying on conversational memory or treating proposals as approved design.

> This document is a handoff snapshot. Before acting on any branch, PR or CI state, re-read GitHub because remote state can change after this handoff was prepared.

## 1. How to resume

Start by reading, in order:

1. `HELIOS_MASTER_SPEC.md` — normative project and architecture authority.
2. `DECISIONS.md` — approved decisions and unresolved questions.
3. `STATUS.md` — verified project state; keep it evidence-based.
4. `docs/PHASE_A_FOUNDATION.md` — deliberately bounded first symbolic foundation.
5. `ROADMAP.md` — phase order and exit criteria.
6. `docs/DEVELOPMENT_LIFECYCLE.md` and `docs/BRANCHING_AND_RELEASE.md` — change, conflict and integration gates.
7. `docs/EXPERIMENT_BRANCHES.md` and the relevant branch's `EXPERIMENT.md`.
8. The current PRs and workflow runs linked below.

Use the repository as the source of truth, not this handoff alone. Verify all branch heads and PR states at the start of the next session.

## 2. Stable project facts

As of this handoff:

- Helios is a local-first personal cognitive computing framework with a long-term hardware and operating-system ecosystem vision.
- The project remains at **concept/specification/research stage**. There is no runtime implementation.
- Not implemented: cognitive executive, symbolic inference runtime, knowledge store, memory manager, parser, planner, action broker, hardware/device adapters, NPB runtime, UI, custom OS, conformance suite or capability benchmarks.
- Phase A is the first intended runtime slice, but it has not started.
- Rust remains a leading systems-language candidate, not an approved final selection.
- Soufflé/Ascent are research candidates only. No Datalog/rule engine has been selected.
- SQLite remains a persistence candidate, not an approved storage architecture.
- Host OS, target hardware/resource profile, exact Phase A domain, rule language fragment and provenance output contract are not fully decided.

### Non-training and cognitive boundaries

Preserve these approved constraints:

- No model training, fine-tuning, adaptation, weight updates or optimizer-state learning.
- No neural inference, LLM/transformer, learned embedding or model-based reasoning inside cognition, planning, decisions, memory governance or action authorization.
- Frozen model inference is permitted only within a strictly isolated, optional Neural Perception Boundary (NPB), solely for perception. Outputs are untrusted observations and cannot gain authority from schema validity.
- NPB is optional and is not a Phase A dependency.
- Cognitive memory is ephemeral by default. Cross-task/session retention requires explicit, scoped, revocable authorization. Security/action audit data is separated from cognitive memory.
- External content is untrusted data. Reasoning cannot grant itself privileges.
- Reasoning and privileged hardware execution remain separate.
- No arbitrary shell execution, planning or hardware action in Phase A.
- Deterministic symbolic behavior requires fixed/canonical inputs, state, rules and execution profile. Timeouts, resource exhaustion and unsupported cases are indeterminate/unknown, not proofs.

### Current Phase A boundary

Phase A is intended to prove only:

- typed entities, facts/claims, relations and source provenance;
- task-scoped evidence ledger;
- one bounded rule-evaluation path;
- explicit derivation/evidence traces;
- contradiction retention without silent overwrite;
- deterministic canonical replay;
- task memory allocation, expiry and cleanup.

It excludes planning, broad NLP, live repository crawling, NPB/model inference, SMT/ASP/general solvers, durable episodic/semantic memory by default, hardware actions, drivers and OS integration.

## 3. Approved governance and decisions

The master specification remains authoritative. Relevant approved decisions in `DECISIONS.md`:

- DEC-012 — frozen foundation-model inference only inside isolated NPB for perception.
- DEC-013 — ephemeral-by-default cognitive memory and explicit scoped persistence.
- DEC-014 — PerceptionObservation v1 uses JSON Schema 2020-12, RFC 8785 JCS canonicalization and SHA-256 digests.
- DEC-015 — `main` is the sole stable authoritative branch.
- DEC-016 — controlled research-to-release lifecycle and explicit conflict reconciliation.
- DEC-017 — no force-push/history rewrite, fabricated CI or intentional branch-protection bypass.

Do not silently approve the research proposal in PR #120 by changing a status document or decision register. The owner must decide whether to approve the first domain and fixture semantics.

## 4. Repository and branch snapshot

### Current stable branch

- `main`: `6f3585f86012e4037cc531a733851b696de7980a`
- Protected: yes, according to the branch listing.
- PR #120 was merged as `6f3585f86012e4037cc531a733851b696de7980a`; it adds only non-normative domain research and a synthetic fixture.
- Post-merge repository-validation runs [47522290589](https://github.com/shreyashjagtap157/Helios/actions/runs/47522290589) and [47522343771](https://github.com/shreyashjagtap157/Helios/actions/runs/47522343771) both completed successfully on this SHA.
- The workflow is a documentation/repository validator only. It does not exercise a Helios runtime.

### Experiment branches

All six original experiment branches were safely advanced to the prior stable baseline using merge commits preserving their original experiment commits. The first-domain research branch was then merged through PR #120 and GitHub automatically deleted that source branch. The remaining five spike branches and `dev` were safely advanced to the new stable baseline using non-forced merge/fast-forward updates. No force-push was used. The following heads were verified after PR #120 merged:

| Branch | Verified head | State vs `main` |
|---|---|---|
| `spike/rust-core-feasibility` | `c38894627cbcfbe37c3a24785bdfe75375b499cc` | Ahead 2, behind 0 |
| `spike/datalog-engine-comparison` | `a5c5d02874d62aa816ab4ee8205b3470b2e2d832` | Ahead 4, behind 0 |
| `spike/storage-and-provenance` | `c57573bd83ffa860ce4d645578b28dcff3859ed6` | Ahead 2, behind 0 |
| `spike/ephemeral-memory-lifecycle` | `24e52635b0a2529e6116cae029ccc02bd47981af` | Ahead 2, behind 0 |
| `spike/npb-sandbox-feasibility` | `75fdfe53b5264662b7e4ccabab4425337442f85f` | Ahead 2, behind 0 |
| `dev` | `6f3585f86012e4037cc531a733851b696de7980a` | Identical |

The experiment branches are planning/research areas. Their existence is not evidence of implementation. Before adding new work, verify each head again and update from current `main` non-destructively if needed.

### Other branch

- `docs/community-contributor-readiness` is the head for draft PR #118. Do not treat it as stable or merge it while it remains a draft.

## 5. Pull requests

### PR #120 — first-domain research (merged)

[PR #120: research: propose a bounded Phase A domain and fixture](https://github.com/shreyashjagtap157/Helios/pull/120)

- Merged on 2026-12-05 as merge commit `6f3585f86012e4037cc531a733851b696de7980a`.
- The successful PR validation run was [47521954365](https://github.com/shreyashjagtap157/Helios/actions/runs/47521954365), job `docs`.
- Codex re-review completed against the final PR head `b786c567...` and reported no findings/unresolved findings. The earlier cycle-policy finding was explicitly addressed and its thread resolved.
- Merge integrated research evidence only. It did not approve the recommended domain, change normative requirements or authorize runtime implementation.

Merged files:

- `experiments/first-domain/DOMAIN_SELECTION_RESEARCH.md` — qualitative comparison of four candidate domains, weighted criteria, representative tasks, rationale and limitations.
- `experiments/first-domain/dependency-graph-v0.json` — synthetic dependency graph with positive reachability, provenance, both/neither states, superseded historical snapshot, retraction and cycle/self-edge rejection cases.
- Root `EXPERIMENT.md` — first-domain experiment protocol and research state, updated with the merged research deliverables.

**Proposal, not approved decision:** structured software-project dependency knowledge is recommended as the first domain. Its score is a qualitative estimate, not a benchmark. The owner must still approve/reject the domain and its semantics explicitly.

The fixture uses a domain-specific DAG admission rule. Active positive dependency snapshots must be acyclic and cannot contain self-edges. Cycles/self-edges are rejected with `INVALID_GRAPH_CYCLE` before inference and produce no reachability results. This is specific to the proposed dependency demonstration and must not be generalized as a rule for all Helios knowledge graphs.

Outstanding research work:

- Negative evidence for a direct edge is not propagated through positive transitive closure in v0.
- A missing relation is neither/unknown, not refutation.
- Stale data is represented by explicit superseded/current snapshots, not an implicit wall-clock freshness threshold.
- The snapshot model does not settle general temporal validity or source-authority ranking.
- The fixture is not yet a normative schema or an implementation test.
- A-006 needs a separate generated resource-stress fixture.
- A-007/A-008 need real task-lifecycle and restart tests.
- A-010 needs broader invalid-input and semantic-validation cases.

### PR #121 — continuation handoff

[PR #121: docs: add continuation handoff for December 5 research](https://github.com/shreyashjagtap157/Helios/pull/121)

- This handoff, status refresh, experiment-register correction and changelog entry were submitted together through PR #121.
- This PR reference is historical context, not a live status assertion. Re-fetch the PR and `main` refs before continuing.
- The changes are documentation-only; they do not alter normative requirements, approved decisions or implementation state.

### PR #118 — contributor readiness

[PR #118: docs: strengthen contributor onboarding and AI disclosure](https://github.com/shreyashjagtap157/Helios/pull/118)

- State: open draft.
- Branch: `docs/community-contributor-readiness` at `99a012e57f1c13b7e98505a6721ce78944509c4e`.
- Scope: `CONTRIBUTING.md` and `.github/PULL_REQUEST_TEMPLATE.md`, making AI assistance disclosure and contributor accountability explicit.
- No architecture or Helios semantics changed.
- Leave it as a draft unless the repository owner explicitly wants it finalized and reviewed.

## 6. First-domain research details

Candidate comparison uses these qualitative weights:

- Independent acceptance oracle: 25%.
- Provenance/epistemic coverage: 25%.
- Boundedness: 20%.
- Practical usefulness: 15%.
- Safety and data accessibility: 15%.

Proposed scores:

| Candidate | Weighted score |
|---|---:|
| Structured software-project dependency knowledge | 4.80 / 5 |
| Read-only local device inventory/capability facts | 4.25 / 5 |
| Structured task/project planning | 3.20 / 5 |
| Bounded engineering knowledge | 2.80 / 5 |

Scores are estimates for prioritization, not empirical performance. The first candidate avoids live repository crawling, package-manager/version resolution, free-form parsing and project planning; Phase A receives structured facts only.

The fixture contains seven synthetic entities, six sources, six claims and seven expected positive reachability paths. It deliberately preserves separate positive/negative support for one direct dependency. It retains a claim from a superseded snapshot historically but excludes it from the current-snapshot state. It specifies retraction of a premise and invalidation of dependent paths.

## 7. Datalog candidate pre-screen

The Datalog spike has a preliminary report at:

- Branch: `spike/datalog-engine-comparison`.
- File: `PRELIMINARY_RESEARCH.md`.
- Experiment protocol: `EXPERIMENT.md`.
- Branch head: `a5c5d02874d62aa816ab4ee8205b3470b2e2d832`.

Source pre-screen recommendation: compare exactly:

1. **Soufflé 2.5** — compiled Datalog variant that generates native C++; documented C++ embedding interface and proof-tree provenance tooling. Costs include the C++17/CMake/Bison/Flex toolchain and integration/FFI/process boundary. Soufflé extends basic Datalog; the official tutorial warns arithmetic functors can lead to non-terminating programs, so a finite-domain, bounded fragment and watchdog/resource semantics are required.
2. **Ascent 0.8.1** — Rust-embedded Datalog-like macro system with recursive transitive-closure examples and a generated timeout API. Its default crate feature includes parallel-related dependencies; start with default features disabled and the serial path. Reviewed docs do not show a proof-tree interface equivalent to Soufflé, so test explicit relation-column or sidecar provenance. Docs.rs metadata shows only 16.82% item documentation coverage; this is a documentation signal, not a correctness verdict.

Datafrog 2.0.1 is recorded as a lower-level Rust reference, not part of the two-engine comparison; it leaves rule iteration more explicitly to the caller and its release is dated 2019.

No prototype, benchmark, clean offline build, platform validation or adoption decision exists. The actual experiment is blocked on the approved fixture, target host/platform and a precise trace/provenance contract. Compare retraction by clean reload/recompute initially; do not assume either engine supports provenance-aware incremental deletion.

Official sources and detailed test protocol are inside `PRELIMINARY_RESEARCH.md`. Recheck source tags, licenses, dependency manifests, maintenance, platform support and feature configuration at experiment time.

## 8. Validation evidence and limitations

Verified in this session:

- Current `main` repository validator completed successfully after PR #120 merge (runs 47522290589 and 47522343771 on `6f3585f...`).
- PR #120 hosted repository validation passed (run 47521954365, job `docs`).
- The final fixture parsed successfully and a separate scripted oracle matched all seven positive paths, all three paths after retraction, the both/neither states, current/historical snapshot behavior, and both cycle/self-edge rejection cases.
- The cycle-policy review finding was answered and its inline thread resolved; fresh Codex review on the final PR head reported no findings/unresolved findings.
- All remaining experiment branches were synchronized to current `main` with non-forced merges/fast-forward updates; branch comparisons showed zero commits behind. `dev` is identical to `main`.
- PR #120 is merged as research only; the research proposal remains unapproved by the owner.

Not performed:

- No local checkout or local validator execution in this session.
- No runtime/compiler/rule engine prototype.
- No unit/integration/acceptance tests for Helios runtime behavior.
- No benchmarks or resource measurements.
- No DB schema, memory lifecycle, NPB sandbox or platform integration.
- No target hardware/OS inventory.
- No manual confirmation of branch-protection required checks.

A green `docs` workflow validates repository governance, schemas/links/forms and repository structure; it does not demonstrate a working symbolic engine.

## 9. Immediate next actions for the next conversation

1. Re-fetch current `main`, PR #121 and branch refs. Verify the handoff branch is zero commits behind, hosted `docs` validation passed, and no new changes occurred.
2. Review the merged first-domain research and decide explicitly whether to approve, reject or revise the recommended domain and fixture semantics. PR #120's merge is not owner approval.
3. Inspect the first-domain fixture end-to-end. In particular, independently verify:
   - all graph edges and expected reachability paths;
   - the path removed by retracting `claim-002`;
   - the `both`, `neither` and superseded-snapshot expectations;
   - DAG/self-edge rejection happens before the recursive rules;
   - fixture source-to-snapshot linkage and stable claim identity assumptions.
4. Verify real required-check names and protection settings through the GitHub UI/owner admin controls. Do not bypass protection if merge is blocked.
5. Once the domain and fixture semantics are accepted, create a versioned fixture contract and complete missing stress, malformed-input, duplicate-ID and task-lifecycle variants. Map each to requirement IDs and expected outputs.
6. Use the exact same approved fixture in the Soufflé vs Ascent spike. First implement disposable prototypes on the spike branch; do not create production runtime code yet.
7. Keep the Rust-core and storage branches focused. Do not start overlapping competing fixture definitions. Use the approved first-domain fixture as their common reference.
8. After each experiment, record exact environment, source/tag, license, dependency graph, commands, raw results, reproducibility, limitations and result classification. Update `docs/RESEARCH_REGISTER.md` and propose ADR changes; do not automatically change approved decisions.
9. Only after technology/contract gates pass should the project create a supported workspace and implement Phase A. The eventual first vertical slice must prove the acceptance criteria, not simply compile a skeleton.
10. Update this handoff after material milestones, and preserve completed changes on the correct remote before stopping.

## 10. Required reporting discipline

Every continuation report should distinguish:

- **Verified facts** — observed in repository, workflow, test or official source.
- **Approved decisions** — owner-accepted and recorded in `DECISIONS.md`.
- **Proposals** — research recommendations awaiting approval.
- **Implementation** — actual code, not documentation or plans.
- **Validation** — exact commands and checks actually run, with results.
- **Blockers** — access, platform, review, requirement or tooling limits.
- **Open questions** — unresolved design or owner decisions.

Never state that a capability is implemented, tested, validated or released without the evidence required by `docs/DEVELOPMENT_LIFECYCLE.md` and `docs/TESTING_AND_VALIDATION.md`.
