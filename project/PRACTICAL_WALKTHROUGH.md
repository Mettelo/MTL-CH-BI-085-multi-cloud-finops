# Practical implementation walkthrough

This is step-by-step guidance, not completed solution code. FinOps Foundation FOCUS 1.0 1,000-line anonymised sample, optional 10,000 rows if hardware permits. Analyse only observed records and observed currencies, providers and periods. Not live cloud cost management.

## Phase 0 — make inputs ready
Open focus_sample.csv; locate ProviderName, BillingCurrency, BilledCost and EffectiveCost. Sum one currency independently before any grouping. Complete [source manifest](../data/metadata/SOURCE_MANIFEST.md); record file hashes, field mapping and baseline counts before selecting evaluation examples.

### First practical check: open billing data
In Excel/LibreOffice import data/raw/focus_sample.csv as CSV (comma separator, double-quote text). Preserve IDs as text. Locate ProviderName, BillingCurrency, BilledCost and EffectiveCost. Confirm how NULL is written. In a pivot, place BillingCurrency in Rows and BilledCost in Values (Sum); use that as independent reconciliation. Add ProviderName only after checking totals. In Python a simple header check is:

```sh
python -c "import csv; r=csv.DictReader(open('data/raw/focus_sample.csv',encoding='utf-8-sig')); print(r.fieldnames); print(next(r)['BillingCurrency'])"
```

If using Power BI Desktop: Get Data → Text/CSV → Transform Data; set currency fields to text, cost columns numeric and date fields as dates. Apply source-defined nulls, preserve credits. Create separate cost measures grouped by currency; no currency conversion without sourced rates.

## Phase 1 — Prepare

Download sample and check column headers; profile currency, charge categories, billing periods, nulls and duplicates. Retain credit/negative costs rather than dropping them.

**Checkpoint:** Open focus_sample.csv; locate ProviderName, BillingCurrency, BilledCost and EffectiveCost. Sum one currency independently before any grouping.

## Phase 2 — Design

Create typed working table; preserve billed and effective cost separately using decimal/currency-safe precision. Parse Tags only if valid; missing tags remain unallocated, not categorised as waste.

**Checkpoint:** Save decisions and working artefact; verify one example independently.

## Phase 3 — Build and execute

Build billing-currency filter and aggregates by provider, service and period within compatible scope. Reconcile to source totals; distinguish sample period coverage by provider.

**Checkpoint:** Record commands, settings and raw evidence before scoring.

## Phase 4 — Validate and compare

Identify top 5 service/provider cost drivers and unallocated spend by currency; review candidates for investigation, not asserted savings. Evaluate one explicit hypothetical percentage reduction with sensitivity and label it illustrative.

**Checkpoint:** Reconcile actual vs expected including failures; retain denominators.

## Phase 5 — Review and hand over

Produce dashboard or reproducible HTML report, reconciled tables and recommendations; cite FOCUS definitions.

**Checkpoint:** Link to evidence and write honest stakeholder decision with limitations.


## Metrics
billed/effective total = sum of chosen cost by currency; allocation coverage = known allocation cost / relevant cost base with signed-credit caveat; service share = service cost / compatible currency total, undefined if denominator zero.

| ID | Acceptance evidence |
| --- | --- |
| AC1 | Billed and effective cost reconcile separately to raw values per currency to ≤0.01 rounding difference; never sum currencies. |
| AC2 | All rows retained or exceptions explicitly reconciled; negative charges and missing tags handled. |
| AC3 | Five source rows traced to aggregation; dashboard labels sample coverage, currency and cost basis. |
| AC4 | No claim of realised savings or full enterprise billing from sample; hypothetical reduction clearly labelled. |


Save clean rerun instructions. If criterion unmet, report gap rather than claim readiness.
