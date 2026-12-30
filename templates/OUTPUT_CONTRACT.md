# Exact submission output contract

Minimum required output fields and grain. CSV UTF-8 headers, JSONL one JSON object per line; rates 0–1 unless labelled percent; missing values blank/null with reason. These templates are not answers. Populate actual results. Other D1–D4 files in [deliverables](../project/DELIVERABLES.md) remain required.

| Output path | Required keys/columns | Grain |
| --- | --- | --- |
| outputs/reconciliation.csv | billing_currency,cost_basis,raw_rows,clean_rows,excluded_rows,raw_total,clean_total,excluded_total,difference | two cost bases per currency |
| outputs/cost_drivers.csv | billing_currency,cost_basis,provider,service,total_cost,share,rank,period_start,period_end | top five per currency and chosen basis |
| data/processed/billing_clean.csv | source_row_id,ProviderName,BillingCurrency,BilledCost,EffectiveCost,ServiceName,BillingPeriodStart,allocation_status | include required source columns and all retained records |


## Review
Reconcile billed and effective totals separately to ≤0.01 per currency, explain exclusions, preserve negative charges; 5 source rows traced; no cross-currency sum or full-enterprise claim; savings scenarios explicitly hypothetical.

Report scope, data and licence, methodology, measured results, failed checks, limitations and evidence-backed recommendation. Record actual tool version and rerun command. For source-restricted derived files provide reproducible build plus small approved evidence rather than republishing.
