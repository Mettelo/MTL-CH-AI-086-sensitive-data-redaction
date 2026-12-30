# Download and access guide

Start here before implementation. Source links are publisher-listed or constructed from official documented API queries. Not every binary/API endpoint has been end-to-end downloaded by Mettelo; open and check actual inputs before commencing.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks and outstanding external transfer status.


All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed. Run `python scripts/check_inputs.py` from repository root. The optional helper checks format, field names, minimum record counts and hashes without overwriting. --download attempts only the listed official endpoints and does not certify availability. --prepare copies/builds local publisher inputs. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

## Required inputs
Included synthetic labelled JSONL with safe example.invalid email domains, fictional phone numbers and generated aliases. No external downloads required for data.

### Included starter files (no third-party data download needed for these)
- [documents.jsonl](samples/documents.jsonl)
- [annotations.jsonl](samples/annotations.jsonl)
- [fixture_rules.md](samples/fixture_rules.md)

Click a file → Download raw file or clone/download ZIP of repository. Keep originals read-only; expected results are evaluation oracles, never model inputs. The fictional fixtures are not actual company data.

No external dataset required. Use the supplied Mettelo fictional pack.

## Where to go and what to do
1. Create `data/raw/` and `data/processed/` locally if missing. Download each required file using the exact route above; do not download an entire national dataset or repository unnecessarily. If an official ZIP is offered, extract it locally before opening files.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Open DEV001 in documents.jsonl and matching annotations. Compare text[start:end] with label text; verify clean controls have no annotation.

**Fields to inspect:** documents: doc_id, split, text; annotations: doc_id, entity_type, start, end, text (zero-based half-open Python string offsets). Do not feed annotations to detector.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Reuse and attribution
- Mettelo-authored synthetic data intended for this challenge; no third-party dataset is required.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
