# Acceptance criteria

| ID | Acceptance evidence |
| --- | --- |
| AC1 | 100 held-out documents tested, labels not used as detection inputs; at least 10 clean controls included. |
| AC2 | All label offsets validated against original; overlapping spans handled deterministically; redacted text is not sent externally. |
| AC3 | Report per-type precision/recall/F1 and leaks; proposed pilot target ≥95% recall on email/phone and ≥90% precision overall; below target means revise. |
| AC4 | No real PII, no production compliance claims; all detection misses documented. |


## Metric contract
precision=TP/(TP+FP), recall=TP/(TP+FN), F1=2PR/(P+R); exact span/type matching with zero-denominator N/A; leak docs=count of documents with at least one labelled value retained.

## Procedure
1. Freeze scope and expected results before scoring. Do not feed reference answers to model/validator.
2. Execute every required case, record failure/time-out and keep full denominator.
3. Independently inspect at least five applicable source/fixture checks. For a workbook trace evidence to original input.
4. Save actual vs expected, pass/fail, evidence path and reason using [test template](../templates/TEST_RESULTS.md).
5. Clean rerun representative cases; report actual command, date and outcome. No fabricated pass.

A below-threshold model can be an honest completed evaluation; do not recommend release if target fails. Mandatory safety/source/reproducibility failures are incomplete until resolved.

## Participant completion gate

200 document results (100 held-out × two modes); ≥95% email/phone recall and ≥90% overall precision for proposed pilot; report misses and clean false positives; no real PII.

Validate the [output contract](../templates/OUTPUT_CONTRACT.md). Pilot targets are decision rules, not achieved results. Retain full failure denominators.
