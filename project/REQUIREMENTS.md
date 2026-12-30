# Requirements

Is the proposed redaction pipeline sufficiently reliable for a limited human-reviewed pilot?

## Functional
- FR1: Open documents and annotations. Confirm labels match substrings and no real personal data. Keep held-out annotations unavailable to detector and separate from development.
- FR2: Implement baseline pattern redaction for email, telephone and reference IDs; optionally use Presidio/name recogniser. Define expected name format based on development cases only.
- FR3: Implement span conflict handling and consistent placeholders; preserve original text separately and log category/count only. Produce redacted outputs.
- FR4: Evaluate on 100 held-out docs using exact span + category precision/recall/F1 and document leak count; compare baseline vs improved detector, include normal controls and examples of false positives.
- FR5: Recommend human review when confidence is low; discuss dataset artificiality and limits. Do not claim production compliance.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | 100 held-out documents tested, labels not used as detection inputs; at least 10 clean controls included. |
| AC2 | All label offsets validated against original; overlapping spans handled deterministically; redacted text is not sent externally. |
| AC3 | Report per-type precision/recall/F1 and leaks; proposed pilot target ≥95% recall on email/phone and ≥90% precision overall; below target means revise. |
| AC4 | No real PII, no production compliance claims; all detection misses documented. |

