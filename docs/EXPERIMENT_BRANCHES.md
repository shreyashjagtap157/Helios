# Experimental Branch Register

The branches below were initially created from the merged stable `main` baseline and fast-forwarded to `f8da79fc47940dcda954b810aa32548e28fa7348` before their experiment plans were committed. They are isolated research/spike workspaces. Branch creation does not imply implementation, validation or approval.

| Branch | Question | Deliverable | Merge policy |
|---|---|---|---|
| `research/first-domain-and-acceptance-fixtures` | Which bounded first domain gives Helios testable value? | Use-case comparison, domain choice proposal and gold acceptance fixtures | Merge research report/fixtures only after review |
| `spike/rust-core-feasibility` | Is Rust suitable for the initial symbolic core on the target host? | Minimal compile/run experiment, dependency/platform report and measured resource profile | Prototype code is disposable; merge selected implementation only through a later feature PR |
| `spike/datalog-engine-comparison` | Which one rule engine best satisfies Phase A semantics? | Same-fixture comparison of Soufflé and one Rust-native candidate | Merge benchmark report and ADR; do not merge both engines |
| `spike/storage-and-provenance` | Which local persistence approach supports provenance, transactions and migration? | SQLite/alternative comparison, crash/migration/backup test report and schema proposal | Merge evidence and selected design, not unreviewed database code |
| `spike/ephemeral-memory-lifecycle` | Can task memory reliably expire and remain absent after restart without opt-in? | State model, lifecycle prototype, crash-cleanup and deletion test report | Merge lifecycle contract/tests after review |
| `spike/npb-sandbox-feasibility` | Can a separate perception process be isolated from cognition and privileged resources? | Dummy-process sandbox experiment and negative-access evidence; no model required | Optional; never block Phase A and never merge model artifacts without separate admission |

## Shared experiment protocol

Every branch must add an `EXPERIMENT.md` describing:
- hypothesis and exact research question;
- baseline and alternatives;
- scope and explicit exclusions;
- requirement/decision links;
- target platform and environment;
- fixtures, datasets and rights;
- metrics, resource limits and stopping criteria;
- dependency versions, licenses and supply-chain review;
- reproducible commands and raw result locations;
- result classification: supported, rejected, inconclusive or deferred;
- spec/ADR changes proposed;
- cleanup and merge recommendation.

Do not start overlapping experiments with incompatible fixtures. The first-domain branch owns the initial acceptance fixture proposal. Other branches may create temporary fixtures but must converge on the approved fixture format before comparative results are considered.

## Ordering

1. First-domain and acceptance fixtures.
2. Rust core, Datalog engine and storage/provenance spikes using the same fixtures.
3. Ephemeral-memory lifecycle spike.
4. Optional NPB sandbox spike in isolation.

No branch is authorized to create the production workspace or claim a supported Helios capability. That begins only after Phase 4 decisions and Phase A specification approval.
