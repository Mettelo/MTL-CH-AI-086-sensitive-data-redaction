# Data dictionary — initial contract

**Grain and source:** Included synthetic labelled JSONL with safe example.invalid email domains, fictional phone numbers and generated aliases. No external downloads required for data.

**Expected fields:** documents: doc_id, split, text; annotations: doc_id, entity_type, start, end, text (zero-based half-open Python string offsets). Do not feed annotations to detector.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
