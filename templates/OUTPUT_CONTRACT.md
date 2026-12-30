# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| outputs/redacted.jsonl | doc_id,mode,redacted_text,entity_count,leak_flag | 200 held-out records across both modes |
| outputs/metrics.csv | mode,entity_type,tp,fp,fn,precision,recall,f1,heldout_docs,leak_docs | per category + overall per mode; zero denominator N/A |
| outputs/document_results.csv | doc_id,mode,prediction_count,reference_count,tp,fp,fn,leak_flag,clean_control | 200 rows, no raw labels |


## Review
200 document results (100 held-out × two modes); ≥95% email/phone recall and ≥90% overall precision for proposed pilot; report misses and clean false positives; no real PII.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
