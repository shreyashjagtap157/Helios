# Helios Neural Perception Boundary (NPB)

**Status:** Normative design derived from HEL-PER-001 through HEL-PER-011.  
**Authority:** HELIOS_MASTER_SPEC.md.  
**Implementation:** Not implemented.

## Purpose

The NPB is a quarantined sensory peripheral. Its only permitted purpose is to transform a supplied sensory or unstructured input into bounded, typed candidate observations.

It does not reason, plan, decide, interpret user intent, manage memory, choose tools, authorize actions, write knowledge or generate the system's answer. It cannot determine whether its output is true. Model inference is permitted only inside this boundary; training, fine-tuning, distillation, parameter updates, learned memory/retrieval and neural cognition remain prohibited.

## Security profile

The initial supported profile is local-only and network-denied. The NPB receives read access only to the input for the current request, access only to approved immutable model artifacts, bounded compute/memory/time and a bounded output channel.

It receives no access to cognitive memory, durable knowledge, rules, task history, credentials, shell, arbitrary filesystem paths, process spawning, action broker, device-control interfaces, plugins, tools, network or generic IPC to the executive. Schema validation occurs outside the NPB trust domain. A process boundary alone is not proof; concrete OS sandbox controls and negative access tests are required.

## Frozen deployment manifest

Each admitted deployment pins publisher, immutable model ID/version, SHA-256 weights digest, processor/tokenizer digest, preprocessing/configuration digests, inference configuration digest, runtime version/build digest, backend, hardware profile, precision/quantization, kernel choices and sandbox profile. No automatic downloads, updates, aliases, fallbacks or configuration drift are allowed. A changed artifact or inference-affecting setting requires re-admission and regression testing.

Frozen weights do not guarantee bit-identical outputs across hardware, drivers, kernels, runtimes or backends. The core reproducibility guarantee is scoped to identical validated observations and symbolic configuration. Perception repeatability is measured separately for each pinned execution profile.

## PerceptionObservation v1

The wire format is UTF-8 JSON validated against JSON Schema Draft 2020-12. The normative schema is `../../schemas/perception-observation.schema.json`.

The envelope carries:
- Gateway-issued observation UUID and issuance timestamp.
- Source identity, source-authentication status, modality and capture timestamp where known.
- Raw input byte length, media type, SHA-256 digest and opaque content-addressed reference.
- Preprocessor, model, processor, runtime, backend, hardware and execution-profile provenance.
- Digest of raw model-output bytes for diagnostic correlation; raw unstructured model output is not passed to cognition.
- Zero or more bounded typed candidates: entity, attribute, text segment, spatial region, event, measurement or relation.
- Gateway-stamped epistemic status `UNTRUSTED_CANDIDATE`, authority `NONE` and retention `TASK_EPHEMERAL`.
- An envelope digest over canonical JSON, excluding the integrity object itself.

Candidate text is inert data. Candidate-local references must resolve only within the same envelope. Text segments are length-bounded extracted content and must pass a separate symbolic parser/admission policy before use in any task representation; they can never be interpreted as executive instructions or commands. The schema and semantic validator reject undeclared properties, arbitrary pointers/paths/URIs, executable markup, tool calls, policy/authority fields and malformed references. Model scores are untrusted metadata, not calibrated confidence, truth or authorization.

The gateway—not the model—issues the observation ID/timestamp and stamps epistemic status, authority and retention.

## Canonicalization and integrity

Hash the exact raw input bytes with SHA-256 before model processing. After schema validation, remove the envelope's integrity object, canonicalize the remaining JSON using RFC 8785 JCS, UTF-8 encode it and calculate SHA-256. Store the result in `integrity.payload_digest_sha256`.

RFC 8785 is an Informational RFC, not an Internet Standards Track specification. Implementations must pass its test vectors and reject duplicate object keys, invalid Unicode and values outside I-JSON/JCS constraints. Do not normalize strings before hashing.

Integrity, authenticity and epistemic support are separate:
- **Integrity:** bytes match the digest.
- **Authenticity:** source identity is supported by signature, device attestation or authenticated transport, where available.
- **Epistemic support:** a claim is supported under Helios source/corroboration policy.

A hash proves neither source identity nor truth.

## Admission gateway

The trusted gateway:
1. Enforces byte, nesting, string, candidate-count and processing-time limits.
2. Validates JSON Schema and semantic cross-field/reference constraints.
3. Verifies input and envelope digests.
4. Verifies model/runtime/processor/sandbox manifests against an allowlist.
5. Attaches source attestation status separately from model claims.
6. Stamps `UNTRUSTED_CANDIDATE`, `NONE` and `TASK_EPHEMERAL`.
7. Delivers the envelope as read-only task-local input.
8. Leaves belief admission, contradiction handling and durable persistence to symbolic policies.

JSON Schema `format` keywords such as `uuid` and `date-time` may be annotation-only unless format assertion is enabled. Implementations must explicitly assert these formats, reject duplicate JSON object keys, enforce I-JSON/JCS constraints and validate numeric finiteness. Semantic checks beyond schema validation are mandatory: references must resolve; normalized coordinates must be in range; rectangle bounds must be ordered; numeric values must be finite; all limits must be enforced. Malformed or unverifiable data is rejected or retained only in a separate quarantine diagnostic channel, never partially trusted.

## Semantic validation invariants beyond JSON Schema

JSON Schema validates the envelope's structural shape. It does not, by itself, enforce every cross-field or collection-wide invariant required by Helios. The trusted admission gateway MUST apply the following checks after parsing and schema validation and before the envelope is visible to the symbolic core:

1. **Raw-input digest binding:** parse the digest from `capture.content_ref` and require it to equal `capture.raw_input_sha256` exactly. A mismatch rejects the entire envelope. The content reference is an opaque content-addressed identifier, not a fetchable path or arbitrary URI.
2. **Candidate identifier uniqueness:** every `candidate_id` MUST be unique within the envelope. Duplicate identifiers reject the entire envelope; the gateway must not silently choose the first or last occurrence.
3. **Reference integrity:** every candidate-local reference (including subject, region, source and relation endpoints) MUST resolve to exactly one candidate in the same envelope, and the referenced candidate kind MUST be compatible with the reference's declared role. Missing, ambiguous, self-invalid or type-incompatible references reject the envelope.
4. **JSON parser safety:** reject duplicate object member names before ordinary object materialization, invalid Unicode, non-I-JSON values, non-finite numbers and values that cannot be represented by the RFC 8785 canonicalization profile.
5. **Format assertion:** actively validate `uuid` and `date-time` formats; do not rely on annotation-only JSON Schema format behavior.
6. **Bounds and geometry:** enforce byte, nesting, string, array, candidate-count and processing-time limits; require finite numeric values; enforce normalized coordinate ranges and ordered rectangle bounds.
7. **Authority invariants:** require gateway-stamped `epistemic_status=UNTRUSTED_CANDIDATE`, `authority=NONE` and `retention=TASK_EPHEMERAL`. Reject any envelope whose trusted gateway metadata is absent or inconsistent.
8. **Integrity order:** verify the raw input digest against the exact captured bytes; validate the envelope; remove the `integrity` member; canonicalize the remaining envelope using RFC 8785 JCS; then compare the calculated SHA-256 digest with `integrity.payload_digest_sha256`. Do not normalize strings or silently repair malformed input before hashing.

The first two invariants address collection/cross-field relationships that the current JSON Schema cannot express portably. They are normative application-level requirements, not optional recommendations. A schema-valid envelope that fails any semantic check is rejected and never partially admitted.

### Required negative and positive tests

- Matching `content_ref` and `raw_input_sha256` is accepted; a one-character mismatch is rejected.
- Distinct candidate IDs are accepted; duplicate IDs across different candidate kinds are rejected.
- Every supported reference type resolves to one compatible candidate; missing, duplicate and wrong-kind targets are rejected.
- Duplicate JSON keys, invalid Unicode, NaN/Infinity and malformed timestamps are rejected.
- A valid digest with false content is not treated as truth or source authenticity.
- Invalid envelopes cannot create facts, alter policy, persist memory or trigger actions.

## Failure and validation

NPB outage, timeout, unsupported input, malformed output or failed manifest/digest verification returns unavailable/unknown. There is no fallback to a hosted LLM, an unreviewed model or neural reasoning. The symbolic core remains operational with the NPB disabled.

Acceptance tests must demonstrate denied access to memory/rules/executive/tools/secrets/network/action broker; rejection of malformed and oversized envelopes; resistance to command smuggling in text segments; detection of model/runtime/processor/quantization changes; integrity failure after byte changes; no truth promotion from a valid digest; NPB outage isolation; and no policy/action change from adversarial image, document or audio content.

## References

- JSON Schema 2020-12: https://json-schema.org/specification
- RFC 8785 JCS: https://www.rfc-editor.org/rfc/rfc8785.html
- OWASP LLM01:2025 Prompt Injection: https://genai.owasp.org/llmrisk/llm01-prompt-injection/
- NIST AI 600-1 Generative AI Profile: https://doi.org/10.6028/NIST.AI.600-1
