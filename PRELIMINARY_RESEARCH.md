# Preliminary Rule-Engine Research — 2026-12-05

**Status:** Source pre-screen complete; no benchmark, prototype or engine decision has been made.  
**Depends on:** Approval of the first-domain fixture and confirmation of the target host/platform.  
**Authority:** Research input only. DEC-006/012/013/014/015/016/017 and the master specification remain unchanged.

## 1. Scope

Compare one compiled Datalog engine with one Rust-native Datalog-like engine against the same bounded Phase A fixture:

- **Soufflé 2.5** — Datalog variant that synthesizes native parallel C++ from logic specifications.
- **Ascent 0.8.1** — Rust-embedded logic programming system with Datalog-like rules.

The first-domain PR #120 currently proposes structured software-project dependency knowledge, but its fixture/domain remain non-normative and owner approval is pending. The head-to-head experiment must not freeze fixture semantics before that gate.

## 2. Source-verified pre-screen

### 2.1 Soufflé 2.5

Official project documentation describes Soufflé as a Datalog variant that synthesizes a native parallel C++ program from a logic specification. Its C++ interface supports program instantiation, input relation population, execution and reading output relations. The generated program can be embedded into a C++ application rather than invoked only as a standalone executable.

The project also documents proof-tree provenance. The CLI `-t explain` interface can explain a derived tuple and show the input/intermediate tuples and rules used. The documentation describes minimal-height proof trees. The programmatic availability and stable machine-readable form of explanations must be verified in the spike; a human-oriented CLI is not automatically a production trace API.

The current release listing identifies 2.5 as the latest tagged release. The 2.5 release was published on 2025-03-24. The official project repository shows activity later than that release, so release recency and repository maintenance activity must be tracked separately rather than inferred from one another.

The documented build requires CMake 3.15+, Python 3, a C++17 compiler, Bison 3.6+, and Flex; several capabilities such as OpenMP, SQLite I/O, SWIG and zlib are optional build features. The project documents Linux, macOS and Windows/Visual Studio build paths, but the feasibility spike must prove the actual target OS/toolchain path. The C++ integration route introduces a native toolchain and an FFI or process-boundary decision for a Rust-first Helios core.

Soufflé extends conventional finite-domain Datalog with arithmetic functors and other extensions; official documentation warns that programs can be written that do not terminate. The Phase A profile must therefore prohibit or tightly constrain non-finite-generating constructs, validate rule admission, enforce resource budgets and treat timeout/resource exhaustion as indeterminate rather than proof.

License pre-screen: the project identifies the Universal Permissive License (UPL) 1.0. A production dependency review must inspect the exact source tag, bundled notices and transitive dependencies before adoption.

### 2.2 Ascent 0.8.1

Ascent is described as a logic-programming system similar to Datalog embedded in Rust through macros. Its published examples include recursive graph transitive closure, which is directly relevant to the proposed dependency fixture. This offers a comparatively direct integration path if Rust is selected for the trusted core.

The 0.8.1 crate release is dated 2026-08-29 and the crate metadata identifies an MIT license. The crate exposes a default `par` feature, which pulls in optional parallel-related dependencies; the serial/minimal profile should be evaluated with default features disabled, then parallel mode should be tested separately only if justified. The published dependency graph includes `ascent_base`, `ascent_macro`, `boxcar`, `cfg-if`, `hashbrown`, `pastey`, `rustc-hash`, `web-time`, and optional parallel dependencies such as `dashmap`, `once_cell` and `rayon`. Exact versions and feature resolution must be locked in the experiment manifest.

The project documents stratified negation and aggregation. The README also documents `#![generate_run_timeout]`, which generates a `run_timeout` function for stopping a run after a specified amount of time. The spike must establish the exact timeout API, whether it interrupts all relevant work, its granularity and what partial relation state remains after timeout. It is not enough to see the macro in the docs and assume hard real-time cancellation.

The currently published docs.rs metadata reports 16.82% item documentation coverage (18 of 107 items) for this release. This is a documentation completeness signal, not a correctness or maintenance verdict; source, tests, examples, issue activity and release history require inspection during implementation.

Ascent does not present a Soufflé-style proof-tree API in the reviewed documentation. For Phase A, explicit provenance may need to be encoded through relation columns or an independently tested sidecar/derivation layer. Do not assume the engine can natively return every minimal premise set.

### 2.3 Datafrog (not selected for the two-engine comparison)

Datafrog 2.0.1 is described as a lightweight Datalog engine embedded in Rust, with no separate runtime. Its documented design expects the caller to define and repeatedly apply update rules inside an iteration loop. It is a useful low-level fallback/reference if Ascent proves unsuitable, but including it now would expand the comparison rather than answer the primary compiled-versus-Rust-embedded decision. Its crate release metadata shows 2.0.1 dated 2019-01-02, so current compatibility and maintenance must be assessed before renewed consideration.

## 3. Preliminary comparison (hypotheses, not benchmark results)

| Dimension | Soufflé 2.5 | Ascent 0.8.1 | Experiment required |
|---|---|---|---|
| Integration | Generated C++ program; C++ API or process boundary | Native Rust macro-generated logic program | End-to-end integration complexity and deployment |
| Rule style | Declarative Datalog dialect | Datalog-like embedded Rust DSL | Exact supported fragment and semantic equivalence |
| Recursion | Supported; extended language can express non-terminating programs | Recursive fixed-point evaluation | Boundedness, termination and cycle behavior |
| Provenance | Documented proof-tree tooling | No equivalent proof-tree API identified in reviewed docs | Trace completeness, stable structured form and cost |
| Timeout | External process/runtime watchdog likely needed for a strict bound | Generated timeout function documented | Exact interruption, cleanup and partial-state semantics |
| Parallelism | Native parallel C++ synthesis; OpenMP is optional | Parallel macro/feature path; optional Rayon-related dependencies | Determinism, resource budgets and repeatability |
| Packaging | C++17/CMake/Bison/Flex toolchain and integration boundary | Cargo/Rust dependency graph | Offline reproducible builds, size, platform support and supply chain |
| License | UPL 1.0 | MIT | Exact tag notices and transitive SBOM review |
| Retraction | Must test reload/recompute semantics | Must test relation rebuild/recompute semantics | No incremental-retraction assumptions |

Do not rank either engine based only on language fit, benchmark headline or feature list. Provenance, retraction and timeout behavior are likely to matter more than raw closure speed for Phase A.

## 4. Required head-to-head experiment

### 4.1 Freeze comparable semantics first

Use one approved input fixture and one language-neutral oracle. Keep entity IDs, claim IDs, polarity, source/snapshot references, rule semantics and query set identical. The fixture must include the owner-approved treatment of support/refutation, stale snapshots, cycle rejection and premise retraction. Do not let each engine define its own semantics.

### 4.2 Prototype profile

- Soufflé 2.5 with a small pure finite-domain Datalog subset, C++ interface or an explicitly measured process boundary.
- Ascent 0.8.1 with default features disabled initially; run the documented serial path first.
- Keep parallel execution off until deterministic serial correctness is established.
- Do not add Datafrog, SMT, ASP, graph DBs or another solver to this experiment.
- Do not build a production Helios workspace; both prototypes are disposable.
- No neural inference, NPB, persistent user data or privileged system integration.

### 4.3 Semantic and correctness tests

1. Exact expected positive reachability and derivation path outputs.
2. Input ordering permutations and 100 identical replays.
3. Canonical byte-identical outputs after engine-specific results are normalized.
4. Both support and refutation retained as distinct evidence; neither/unknown not converted into false.
5. Superseded snapshot evidence retained historically but excluded from the current-snapshot query.
6. Premise retraction followed by recomputation; prove that dependent paths disappear and unrelated paths remain.
7. Cycle/self-edge graph admission rejected before engine execution.
8. Duplicate claim identity idempotency/rejection rules.
9. Malformed/unsupported rules and malformed input rejected before evaluation.
10. Stress cases with explicit entity, edge, derivation and output limits.

### 4.4 Provenance tests

- Can each output trace identify exactly which source-backed premise claims produced it?
- Can duplicate proofs be represented without silently discarding distinct evidence?
- Are all valid derivations returned, one canonical derivation, or a minimal proof only?
- Does proof extraction change the output set or require a separate execution mode?
- Is the trace representation structured, stable and suitable for a language-neutral Helios contract?
- Can the trace be bounded without truncating evidence silently?

For Soufflé, compare proof-tree CLI output and any programmatic alternative. For Ascent, prototype explicit premise IDs in relations or a sidecar provenance mechanism. Avoid recursive path-vector enumeration that grows exponentially; measure output explosion and consider bounded proof DAGs or derivation identifiers.

### 4.5 Retraction and determinism

Do not assume either engine maintains provenance-aware incremental deletion. Start from a clean engine instance per fixture and recompute after changing the base claims. A later incremental update experiment is separate. Sort and canonicalize every result outside the engine, but also test whether unstable internal ordering affects trace identity or performance.

### 4.6 Resource and reliability measurements

Record platform/hardware and toolchain versions, clean/offline build, dependency graph, exact license notices, binary/executable size, compile time, startup time, first-run and steady-state latency, peak RSS, CPU time, output volume, timeout response, cancellation, disk use and repeated-run variance. Run a matrix of small, medium and bounded stress fixtures. State whether measurements include process startup, serialization and FFI/IPC overhead.

### 4.7 Decision rule

Select one engine only if it passes semantic correctness, trace obligations, deterministic canonical replay, bounded termination/resource failure semantics, offline builds, license review and target-platform support. If neither passes, implement a smaller restricted evaluator or defer the Phase A runtime; do not weaken the specification to fit an engine's defaults.

## 5. Current recommendation

**Proceed with Soufflé 2.5 vs Ascent 0.8.1 as the focused comparison pair.** This is a research recommendation only, not an adoption decision.

Ascent is the likely lower-friction candidate for a Rust-first core, while Soufflé is a meaningful comparator because it offers compiled parallel execution and documented proof-tree provenance. The decisive risks are whether Ascent can meet provenance/trace obligations without a fragile sidecar, and whether Soufflé's toolchain/FFI/operational boundary is acceptable for the target host. Neither point has been experimentally established.

## 6. Open questions and blockers

- First-domain fixture and DAG admission policy remain proposed until PR #120 is reviewed/approved.
- Target OS, CPU architecture and resource budget are not yet frozen.
- The exact Phase A provenance contract (all proofs vs canonical proof vs minimal proof set) is not fully specified.
- The required retraction semantics (full recomputation initially vs incremental delete) must be decided explicitly.
- The permitted Datalog language fragment and finite-domain/resource constraints require a contract.
- A reproducible Linux and Windows build/deployment comparison has not been run.
- No prototype or performance result exists.

## 7. Official source register

All versions below were checked on 2026-12-05. Recheck tags, licenses, features and supported platforms immediately before any adoption.

### Soufflé
- Project and feature overview: https://github.com/souffle-lang/souffle
- Current release listing: https://github.com/souffle-lang/souffle/releases
- Build requirements and platform instructions: https://souffle-lang.github.io/build
- Install instructions: https://souffle-lang.github.io/install.html
- C++ interface: https://souffle-lang.github.io/interface
- Proof-tree provenance: https://souffle-lang.com/provenance
- Datalog and non-termination caveat: https://souffle-lang.github.io/tutorial
- UPL 1.0 notice: https://github.com/souffle-lang/souffle/blob/master/licenses/SOUFFLE-UPL.txt

### Ascent
- Crate and version history: https://docs.rs/crate/ascent/latest
- README and examples: https://docs.rs/crate/ascent/latest/source/README.MD
- Crate manifest and features: https://docs.rs/crate/ascent/latest/source/Cargo.toml
- Main macro reference: https://docs.rs/ascent/latest/ascent/macro.ascent.html
- Project and license: https://github.com/s-arash/ascent

### Datafrog (reference only)
- Crate and version: https://docs.rs/crate/datafrog/latest
- Implementation usage example: https://github.com/rust-lang/datafrog/blob/master/README.md

## 8. Research state

- Source pre-screen: complete.
- Candidate pair: proposed (Soufflé 2.5 and Ascent 0.8.1).
- Fixture: pending first-domain approval.
- Prototypes: not started.
- Benchmarks: not run.
- Runtime/engine decision: not made.
