# Project brief

## Business problem
Documents may contain fictional identifiers that should be removed before downstream AI use. A detector must balance sensitive-data recall with preserving useful context.

**Scenario:** A simulated document intake service. **Decision owner:** Data protection and AI product lead. Fictional professional assignment, not a live commission.

## Decision
Is the proposed redaction pipeline sufficiently reliable for a limited human-reviewed pilot?

## Scope
120 entirely fictional short documents with labelled spans for email, phone, reference ID and name; 20 development and 100 held-out. No real people, clinical records, live AI submission or re-identification claims.

**Delivery window:** 5–7 days (10–16 hours)

## Work packages
1. Open documents and annotations. Confirm labels match substrings and no real personal data. Keep held-out annotations unavailable to detector and separate from development.
2. Implement baseline pattern redaction for email, telephone and reference IDs; optionally use Presidio/name recogniser. Define expected name format based on development cases only.
3. Implement span conflict handling and consistent placeholders; preserve original text separately and log category/count only. Produce redacted outputs.
4. Evaluate on 100 held-out docs using exact span + category precision/recall/F1 and document leak count; compare baseline vs improved detector, include normal controls and examples of false positives.
5. Recommend human review when confidence is low; discuss dataset artificiality and limits. Do not claim production compliance.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/policy.md; data/metadata/SOURCE_MANIFEST.md | Entity types, split, counts, span matching definition and privacy assumptions. |
| D2 | src/; tests/; requirements.txt | Reproducible baseline and improved redaction workflow, offline processing. |
| D3 | outputs/redacted.jsonl; outputs/metrics.csv | 100 held-out docs, per-category TP/FP/FN and leak count; no raw label values in public logs. |
| D4 | reports/privacy_assessment.md | Error review, target results and limited pilot/no-pilot recommendation. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
