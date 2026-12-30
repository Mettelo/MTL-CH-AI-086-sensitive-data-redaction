# Data-readiness review — 30 December 2026

**Status:** Default data/fixture readiness checks passed on a clean local copy.

```text
OK data/samples/documents.jsonl records: 120
OK data/samples/annotations.jsonl records: 255
OK data/samples/fixture_rules.md records: 1
Input checks: 3 of 3 passed; format/fields/count only.
```

Additional test: all 255 exact-span annotations matched their fictional source text; 13 clean held-out controls confirmed.

The default source is bundled or Mettelo-authored. No separate external dataset download is required. Follow the [download guide](DOWNLOAD_GUIDE.md) and rerun the input check on your machine.

This verifies source format, expected fields and counts only, not the participant's implementation, model performance, production fitness or all software installs. Record your own hashes and scope in the source manifest.
