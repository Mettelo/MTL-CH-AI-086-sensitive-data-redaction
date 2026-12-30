# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/policy.md; data/metadata/SOURCE_MANIFEST.md | Entity types, split, counts, span matching definition and privacy assumptions. |
| D2 | src/; tests/; requirements.txt | Reproducible baseline and improved redaction workflow, offline processing. |
| D3 | outputs/redacted.jsonl; outputs/metrics.csv | 100 held-out docs, per-category TP/FP/FN and leak count; no raw label values in public logs. |
| D4 | reports/privacy_assessment.md | Error review, target results and limited pilot/no-pilot recommendation. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for Data protection and AI product lead, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. 200 document results (100 held-out × two modes); ≥95% email/phone recall and ≥90% overall precision for proposed pilot; report misses and clean false positives; no real PII.
