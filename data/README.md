# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

Included synthetic labelled JSONL with safe example.invalid email domains, fictional phone numbers and generated aliases. No external downloads required for data.



- [documents.jsonl](samples/documents.jsonl)
- [annotations.jsonl](samples/annotations.jsonl)
- [fixture_rules.md](samples/fixture_rules.md)

**Required fields:** documents: doc_id, split, text; annotations: doc_id, entity_type, start, end, text (zero-based half-open Python string offsets). Do not feed annotations to detector.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.
