# Getting started

## Setup
Excel/Power BI or SQL, data cleaning, grouping, financial arithmetic; no cloud account.

**Recommended tools:** Python/pandas, DuckDB or Power BI Desktop/LibreOffice; no paid cloud. Power BI is optional Windows route.

Install [Python](https://www.python.org/downloads/) (3.11 recommended). From repository root run `python -m venv .venv`; activate with `.venv\\Scripts\\Activate.ps1` (Windows PowerShell) or `source .venv/bin/activate` (macOS/Linux). Install chosen dependencies in this environment and record actual versions in requirements.txt.
No paid AI or cloud account is required.

Create your own delivery repository or local copy. Record master commit, tool versions and scope. Do not commit weights, raw restricted data or secrets.

## First session (60–90 minutes excluding downloads/setup)
1. Read [brief](PROJECT_BRIEF.md) and [deliverables](DELIVERABLES.md).
2. Follow [download guide](../data/DOWNLOAD_GUIDE.md) in order. Make data/raw and data/processed if missing. Complete source manifest.
3. Inspect actual fields: ProviderName, BillingCurrency, BilledCost, EffectiveCost, BillingPeriodStart, ChargePeriodStart, ServiceName, ServiceCategory, ChargeCategory, ResourceId, SubAccountId, Tags; check actual null representation and numeric precision.
4. **Checkpoint:** Open focus_sample.csv; locate ProviderName, BillingCurrency, BilledCost and EffectiveCost. Sum one currency independently before any grouping.
5. Save a short evidence note with observed source counts and resolved issues; don't start implementation until required files open.

## Recommended sequence
1. Download sample and check column headers; profile currency, charge categories, billing periods, nulls and duplicates. Retain credit/negative costs rather than dropping them.
2. Create typed working table; preserve billed and effective cost separately using decimal/currency-safe precision. Parse Tags only if valid; missing tags remain unallocated, not categorised as waste.
3. Build billing-currency filter and aggregates by provider, service and period within compatible scope. Reconcile to source totals; distinguish sample period coverage by provider.
4. Identify top 5 service/provider cost drivers and unallocated spend by currency; review candidates for investigation, not asserted savings. Evaluate one explicit hypothetical percentage reduction with sensitivity and label it illustrative.
5. Produce dashboard or reproducible HTML report, reconciled tables and recommendations; cite FOCUS definitions.

Use [practical walkthrough](PRACTICAL_WALKTHROUGH.md) and keep expected case outcomes separate from model input.
