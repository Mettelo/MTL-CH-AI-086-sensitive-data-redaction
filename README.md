# Sensitive Data Detection and Redaction

**MTL-CH-AI-086 · Mettelo Industry Challenge · Privacy engineering / NLP · Intermediate · 5–7 days (10–16 hours) · Independent or optional peer review**

## Business problem
Documents may contain fictional identifiers that should be removed before downstream AI use. A detector must balance sensitive-data recall with preserving useful context.

**Scenario:** A simulated document intake service. **Decision owner:** Data protection and AI product lead. Fictional professional assignment, not a live commission.

## Decision
Is the proposed redaction pipeline sufficiently reliable for a limited human-reviewed pilot?

## Scope
120 entirely fictional short documents with labelled spans for email, phone, reference ID and name; 20 development and 100 held-out. No real people, clinical records, live AI submission or re-identification claims.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. 
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data:** Included synthetic labelled JSONL with safe example.invalid email domains, fictional phone numbers and generated aliases. No external downloads required for data.


- [documents.jsonl](data/samples/documents.jsonl)
- [annotations.jsonl](data/samples/annotations.jsonl)
- [fixture_rules.md](data/samples/fixture_rules.md)

**Prerequisites:** Python, regex, text offsets, precision/recall; NLP optional.

**Tools:** Python 3.11+, Presidio or regex baseline, pytest; local spaCy model optional. No network submission.

**First checkpoint:** Open DEV001 in documents.jsonl and matching annotations. Compare text[start:end] with label text; verify clean controls have no annotation.

## What to do
1. Open documents and annotations. Confirm labels match substrings and no real personal data. Keep held-out annotations unavailable to detector and separate from development.
2. Implement baseline pattern redaction for email, telephone and reference IDs; optionally use Presidio/name recogniser. Define expected name format based on development cases only.
3. Implement span conflict handling and consistent placeholders; preserve original text separately and log category/count only. Produce redacted outputs.
4. Evaluate on 100 held-out docs using exact span + category precision/recall/F1 and document leak count; compare baseline vs improved detector, include normal controls and examples of false positives.
5. Recommend human review when confidence is low; discuss dataset artificiality and limits. Do not claim production compliance.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | config/policy.md; data/metadata/SOURCE_MANIFEST.md | Entity types, split, counts, span matching definition and privacy assumptions. |
| D2 | src/; tests/; requirements.txt | Reproducible baseline and improved redaction workflow, offline processing. |
| D3 | outputs/redacted.jsonl; outputs/metrics.csv | 100 held-out docs, per-category TP/FP/FN and leak count; no raw label values in public logs. |
| D4 | reports/privacy_assessment.md | Error review, target results and limited pilot/no-pilot recommendation. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | 100 held-out documents tested, labels not used as detection inputs; at least 10 clean controls included. |
| AC2 | All label offsets validated against original; overlapping spans handled deterministically; redacted text is not sent externally. |
| AC3 | Report per-type precision/recall/F1 and leaks; proposed pilot target ≥95% recall on email/phone and ≥90% precision overall; below target means revise. |
| AC4 | No real PII, no production compliance claims; all detection misses documented. |


**Metrics:** precision=TP/(TP+FP), recall=TP/(TP+FN), F1=2PR/(P+R); exact span/type matching with zero-denominator N/A; leak docs=count of documents with at least one labelled value retained.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: download and inspect; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [Presidio source and docs](https://github.com/data-privacy-stack/presidio)
- [Faker docs](https://faker.readthedocs.io/)
- [Python regex](https://docs.python.org/3/library/re.html)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
