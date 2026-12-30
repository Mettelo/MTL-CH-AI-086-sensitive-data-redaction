# Getting started

## Setup
Python, regex, text offsets, precision/recall; NLP optional.

**Recommended tools:** Python 3.11+, Presidio or regex baseline, pytest; local spaCy model optional. No network submission.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
No paid AI or cloud account is required.

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Follow [download guide](../data/DOWNLOAD_GUIDE.md) in order. Make data/raw and data/processed if missing. Complete source manifest.
3. Inspect actual fields: documents: doc_id, split, text; annotations: doc_id, entity_type, start, end, text (zero-based half-open Python string offsets). Do not feed annotations to detector.
4. **Checkpoint:** Open DEV001 in documents.jsonl and matching annotations. Compare text[start:end] with label text; verify clean controls have no annotation.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Open documents and annotations. Confirm labels match substrings and no real personal data. Keep held-out annotations unavailable to detector and separate from development.
2. Implement baseline pattern redaction for email, telephone and reference IDs; optionally use Presidio/name recogniser. Define expected name format based on development cases only.
3. Implement span conflict handling and consistent placeholders; preserve original text separately and log category/count only. Produce redacted outputs.
4. Evaluate on 100 held-out docs using exact span + category precision/recall/F1 and document leak count; compare baseline vs improved detector, include normal controls and examples of false positives.
5. Recommend human review when confidence is low; discuss dataset artificiality and limits. Do not claim production compliance.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
