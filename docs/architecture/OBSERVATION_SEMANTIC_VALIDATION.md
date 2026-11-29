# Perception Observation Semantic Validation Contract

**Status:** Normative implementation contract derived from HEL-PER-004, HEL-PER-009, HEL-PER-010 and HEL-PER-011.  
**Authority:** `HELIOS_MASTER_SPEC.md`.  
**Implementation:** Not implemented.

## 1. Why a second validation layer exists

JSON Schema Draft 2020-12 validates structural constraints. The current PerceptionObservation schema cannot portably express every relationship between sibling fields or uniqueness of a selected property across an array of heterogeneous candidate objects. Therefore, schema validation is necessary but insufficient.

The trusted gateway applies structural validation first and semantic validation second. Neither stage establishes truth. Only the symbolic knowledge-admission policy can decide whether a candidate is useful evidence for a declared purpose.

## 2. Required semantic invariants

1. `capture.content_ref` must be exactly `sha256:` followed by the digest in `capture.raw_input_sha256`. The digest values must match byte-for-byte.
2. Every candidate has one `candidate_id`; IDs are unique within one envelope across all candidate kinds.
3. Every candidate-local reference resolves to exactly one candidate in the same envelope.
4. Each reference target must have a kind compatible with the reference role (for example, an attribute subject must identify an entity candidate).
5. References may not resolve through arbitrary filesystem paths, URLs, database keys or external pointers.
6. Reject duplicate JSON object member names before materializing ordinary objects.
7. Reject invalid Unicode, non-I-JSON values, NaN, positive/negative infinity and values that cannot be canonicalized under RFC 8785.
8. Actively assert `uuid` and `date-time` formats; format annotation alone is insufficient.
9. Enforce all byte, nesting, string, candidate-count, numeric, geometry and processing-time bounds.
10. Gateway-controlled fields must remain exactly `UNTRUSTED_CANDIDATE`, `NONE` and `TASK_EPHEMERAL`; the model cannot supply or override them.
11. Verify input digest against the exact captured bytes.
12. Verify envelope digest over the canonical envelope with the `integrity` member excluded, using RFC 8785 JCS and SHA-256.
13. Reject the entire envelope on any failed invariant. Never partially admit a malformed envelope or silently repair it.

## 3. Admission sequence

1. Receive bounded raw envelope bytes from the NPB output channel.
2. Parse with duplicate-key detection and strict UTF-8/JSON rules.
3. Validate against the pinned JSON Schema 2020-12 schema with format assertion enabled.
4. Validate the gateway/model/runtime manifest against the approved deployment allowlist.
5. Verify raw input byte length and digest against the captured content.
6. Enforce content-reference/digest equality.
7. Build the candidate-ID index and reject duplicates.
8. Resolve and type-check every candidate-local reference.
9. Enforce numeric, geometry, string, count and resource bounds.
10. Verify gateway-stamped epistemic, authority and retention fields.
11. Canonicalize the envelope without `integrity` using RFC 8785 and verify the SHA-256 digest.
12. Deliver an immutable, read-only task-scoped observation to symbolic admission.
13. Keep rejection diagnostics separate from cognitive memory and action audit.

## 4. Required test cases

| ID | Input condition | Expected outcome |
|---|---|---|
| OBS-001 | Matching content reference and raw-input digest | Accept structural/semantic validation |
| OBS-002 | Digest differs by one character | Reject |
| OBS-003 | Duplicate candidate IDs across different kinds | Reject |
| OBS-004 | All candidate references resolve to compatible unique targets | Accept |
| OBS-005 | Missing, ambiguous or wrong-kind reference | Reject |
| OBS-006 | Duplicate JSON object key | Reject before schema validation |
| OBS-007 | NaN, Infinity or invalid Unicode | Reject |
| OBS-008 | Invalid UUID/date-time despite schema annotation | Reject |
| OBS-009 | Candidate/byte/nesting limit exceeded | Reject |
| OBS-010 | Model attempts to set authority or retention | Reject |
| OBS-011 | Envelope digest mismatch | Reject |
| OBS-012 | Valid digest but false or unsupported proposition | Remain untrusted; no automatic fact promotion |
| OBS-013 | Valid schema but failed semantic invariant | Reject whole envelope |
| OBS-014 | NPB unavailable or times out | Return unavailable/unknown; core remains operational |

## 5. Implementation notes

The semantic validator belongs in the trusted gateway, outside the NPB process. It must be independently testable without loading a model. Keep the validator small and deterministic. Avoid network lookups during validation. The content reference is resolved only by a trusted local content store after digest verification, never by dereferencing model-supplied arbitrary paths.

The JSON Schema remains the wire-shape contract. This document defines additional normative application invariants; a future implementation must test both layers.
