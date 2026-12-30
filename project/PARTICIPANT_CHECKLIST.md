# Start here — participant checklist

## 1. Input setup
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/samples/documents.jsonl | jsonl | 120 |
| data/samples/annotations.jsonl | jsonl | 255 |
| data/samples/fixture_rules.md | text | 1 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. 

## 2. Work sequence
Load 120 docs and 255 annotations; verify offsets and split (20 dev, 100 held-out, 13 clean held-out). Develop baseline and improved detector on dev only. Freeze rules, redact right-to-left with deterministic overlap handling. Score exact span/type matches on held-out twice, not annotations as model inputs.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
200 document results (100 held-out × two modes); ≥95% email/phone recall and ≥90% overall precision for proposed pilot; report misses and clean false positives; no real PII.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
