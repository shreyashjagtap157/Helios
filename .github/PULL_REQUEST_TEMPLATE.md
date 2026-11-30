## Summary

<!-- Describe the change and its user or project impact. -->

## Motivation and scope

<!-- Link the related issue, requirement ID, or decision. State what is intentionally out of scope. -->

Closes #

## Change category

- [ ] Specification or requirements
- [ ] Architecture or research
- [ ] Documentation
- [ ] Repository governance or tooling
- [ ] Implementation (only after implementation is explicitly authorized)
- [ ] Other

## Evidence and validation

**Commands or checks actually run:**

```text
<!-- List exact commands and their results. Write "not run" where applicable. -->
```

**Sources and assumptions:**

<!-- Link authoritative sources. Separate verified facts, proposals, and assumptions. -->

## Helios constraints

- [ ] No model training, fine-tuning, parameter adaptation or learned cognitive embedding was introduced.
- [ ] Any frozen-model inference is confined to the approved isolated NPB perception role; otherwise no model inference dependency was introduced.
- [ ] No proposed capability is described as implemented without source and test evidence.
- [ ] No privileged hardware or operating-system action bypasses the independent authorization boundary.
- [ ] Relevant requirements, decisions, status, roadmap, research register and changelog records were updated.
- [ ] If behavior/specification changed, affected schemas, migrations and regression tests were updated.
- [ ] All blocking review findings are resolved and required CI checks passed on this exact PR head SHA.
- [ ] Compatibility, rollback and local deployment impact were assessed.
- [ ] Security, privacy, failure behavior, and limitations were considered.

## AI assistance disclosure

- [ ] No generative AI or coding agent was used.
- [ ] AI assistance was used; I identified tools/models, versions where practical, and assisted parts below.

**Tools/models and assistance scope:**

**Human review and independent validation performed:**

- [ ] I understand and can explain every submitted change.
- [ ] I checked source provenance and licence compatibility.
- [ ] I checked for secrets, credentials and personal data.
- [ ] I documented limitations and unverified claims.

## Review checklist

- [ ] The change is based on the intended target branch (main by default).
- [ ] I have read [CONTRIBUTING.md](../CONTRIBUTING.md).
- [ ] Links, Markdown, and structured configuration were checked.
- [ ] Tests or validation results are reported honestly.
