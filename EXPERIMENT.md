# Experiment: Select the First Helios Domain and Acceptance Fixtures

**Type:** Research  
**Status:** Candidate comparison and synthetic fixture drafted; recommendation proposed; cycle-admission review finding addressed; owner approval pending.  
**Base:** Current stable `main`.  
**Owner decision required:** Domain selection after evidence review.

## Question

Which bounded personal-use domain can demonstrate explicit knowledge acquisition, provenance, deterministic symbolic inference, contradiction handling and uncertainty without requiring broad natural-language understanding or neural cognition?

## Candidate domains to compare

- Personal technical/project knowledge and dependency facts.
- Local device inventory and capability reasoning (read-only at first).
- Structured task/project planning.
- A bounded engineering knowledge domain with verifiable rules.

Do not assume one is selected. Score each against data availability, test-oracle quality, representational complexity, safety, user value, privacy and implementation effort.

## Method

1. Define 3–5 representative tasks per candidate.
2. Create explicit input facts, provenance, expected derived results and negative cases.
3. Include conflicting, stale, missing and retracted evidence.
4. Define what Helios must abstain from or ask.
5. Score each candidate using documented criteria and explain trade-offs.
6. Select one domain and freeze a versioned golden fixture set.
7. Map fixtures to HEL-KNO, HEL-SYM, HEL-COG and HEL-EVD requirements.

## Deliverables

- Domain comparison report: `experiments/first-domain/DOMAIN_SELECTION_RESEARCH.md`.
- Proposed first-domain recommendation (owner approval required).
- Experimental synthetic fixture: `experiments/first-domain/dependency-graph-v0.json`.
- Expected derivation traces, contradiction, neither/unknown, stale snapshot, retraction and invalid-cycle rejection cases.
- Phase A acceptance mapping and explicit fixture limitations.

The proposed domain is structured software-project dependency knowledge. It remains a recommendation, not an approved project decision. The fixture is research-only and does not define a normative data contract.

## Exit criteria

A bounded domain is approved; every fixture has an independently checkable expected result; the fixture set covers provenance, contradiction, retraction, uncertainty and deterministic replay. No production runtime code is merged from this research branch.
