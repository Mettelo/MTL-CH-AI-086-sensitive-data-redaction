# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. 120 entirely fictional short documents with labelled spans for email, phone, reference ID and name; 20 development and 100 held-out. No real people, clinical records, live AI submission or re-identification claims.

## Phase 0 — make inputs ready
Open DEV001 in documents.jsonl and matching annotations. Compare text[start:end] with label text; verify clean controls have no annotation. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: verify labels and split
Run from repository root:

```sh
python -c "import json; d=[json.loads(x) for x in open('data/samples/documents.jsonl')]; a=[json.loads(x) for x in open('data/samples/annotations.jsonl')]; print(len(d),len(a)); lookup={x['doc_id']:x['text'] for x in d}; print(all(lookup[x['doc_id']][x['start']:x['end']]==x['text'] for x in a))"
```

Expect 120 documents, 20 development and 100 held-out (derive actual annotation count yourself). Use only development text to design detection; compare output spans with annotations later. Start with DEV001, then one clean control. Preserve plain text and replace spans from right to left to avoid offsets shifting; record placeholder type and count. Never use reference spans to implement detection.

## Phase 1 — Prepare

Open documents and annotations. Confirm labels match substrings and no real personal data. Keep held-out annotations unavailable to detector and separate from development.

**Checkpoint:** Open DEV001 in documents.jsonl and matching annotations. Compare text[start:end] with label text; verify clean controls have no annotation.

## Phase 2 — Design

Implement baseline pattern redaction for email, telephone and reference IDs; optionally use Presidio/name recogniser. Define expected name format based on development cases only.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Implement span conflict handling and consistent placeholders; preserve original text separately and log category/count only. Produce redacted outputs.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Evaluate on 100 held-out docs using exact span + category precision/recall/F1 and document leak count; compare baseline vs improved detector, include normal controls and examples of false positives.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Recommend human review when confidence is low; discuss dataset artificiality and limits. Do not claim production compliance.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
precision=TP/(TP+FP), recall=TP/(TP+FN), F1=2PR/(P+R); exact span/type matching with zero-denominator N/A; leak docs=count of documents with at least one labelled value retained.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | 100 held-out documents tested, labels not used as detection inputs; at least 10 clean controls included. |
| AC2 | All label offsets validated against original; overlapping spans handled deterministically; redacted text is not sent externally. |
| AC3 | Report per-type precision/recall/F1 and leaks; proposed pilot target ≥95% recall on email/phone and ≥90% precision overall; below target means revise. |
| AC4 | No real PII, no production compliance claims; all detection misses documented. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
