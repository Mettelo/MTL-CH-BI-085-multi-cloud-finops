# Multi-Cloud Cost Visibility and FinOps

**MTL-CH-BI-085 · Mettelo Industry Challenge · BI / FinOps / analytics · Intermediate · 5–7 days (8–14 hours) · Independent or optional peer review**

## Business problem
Billing statements have different dimensions, pricing and periods. An operations lead needs to understand expenditure and allocation, without mistaking a small sample or estimated savings for enterprise totals.

**Scenario:** A simulated multi-cloud organisation. **Decision owner:** Cloud finance and platform lead. Fictional professional assignment, not a live commission.

## Decision
Which services and unallocated costs deserve further review, and what data is needed before claiming savings?

## Scope
FinOps Foundation FOCUS 1.0 1,000-line anonymised sample, optional 10,000 rows if hardware permits. Analyse only observed records and observed currencies, providers and periods. Not live cloud cost management.

## Start here
- **[Participant checklist — follow in order](project/PARTICIPANT_CHECKLIST.md)**: input validation, work sequence, evidence contract and success gate. Default licensed dataset now bundled; no separate external data download required.
- [Data download and access guide](data/DOWNLOAD_GUIDE.md) — exact files, direct and alternative routes, local paths, rights and data readiness checks.
- [Getting started](project/GETTING_STARTED.md) — prerequisites, setup and first checkpoint.

**Data:** FOCUS 1.0 anonymised billing sample; real data anonymised by publisher, not complete enterprise spend.

- [FOCUS 1.0 sample CSV (1,000 lines)](https://raw.githubusercontent.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/main/FOCUS-1.0/focus_sample.csv) — [alternative](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/blob/main/FOCUS-1.0/focus_sample.csv); save as `data/raw/focus_sample.csv`.


**Prerequisites:** Excel/Power BI or SQL, data cleaning, grouping, financial arithmetic; no cloud account.

**Tools:** Python/pandas, DuckDB or Power BI Desktop/LibreOffice; no paid cloud. Power BI is optional Windows route.

**First checkpoint:** Open focus_sample.csv; locate ProviderName, BillingCurrency, BilledCost and EffectiveCost. Sum one currency independently before any grouping.

## What to do
1. Download sample and check column headers; profile currency, charge categories, billing periods, nulls and duplicates. Retain credit/negative costs rather than dropping them.
2. Create typed working table; preserve billed and effective cost separately using decimal/currency-safe precision. Parse Tags only if valid; missing tags remain unallocated, not categorised as waste.
3. Build billing-currency filter and aggregates by provider, service and period within compatible scope. Reconcile to source totals; distinguish sample period coverage by provider.
4. Identify top 5 service/provider cost drivers and unallocated spend by currency; review candidates for investigation, not asserted savings. Evaluate one explicit hypothetical percentage reduction with sensitivity and label it illustrative.
5. Produce dashboard or reproducible HTML report, reconciled tables and recommendations; cite FOCUS definitions.

Follow [practical walkthrough](project/PRACTICAL_WALKTHROUGH.md) and [requirements](project/REQUIREMENTS.md).

## Deliverables
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/billing_clean.csv; data/metadata/SOURCE_MANIFEST.md | Typed table, source totals/periods and documented quality issues. |
| D2 | analysis/; outputs/reconciliation.csv | Editable SQL/notebook/PBIX and totals by currency and billed/effective metric. |
| D3 | outputs/dashboard.pdf; outputs/cost_drivers.csv | Interactive/editable source plus export, period, provider/service, unallocated cost and cost-driver table. |
| D4 | reports/recommendations.md | 3 evidence-linked opportunities, sensitivity assumptions, follow-up data required. |

See [detailed handover requirements](project/DELIVERABLES.md) and [exact output fields and blank schemas](templates/OUTPUT_CONTRACT.md). An editable application, code or workbook and actual test evidence are required; screenshots alone do not qualify.

## Success criteria
| ID | Acceptance evidence |
| --- | --- |
| AC1 | Billed and effective cost reconcile separately to raw values per currency to ≤0.01 rounding difference; never sum currencies. |
| AC2 | All rows retained or exceptions explicitly reconciled; negative charges and missing tags handled. |
| AC3 | Five source rows traced to aggregation; dashboard labels sample coverage, currency and cost basis. |
| AC4 | No claim of realised savings or full enterprise billing from sample; hypothetical reduction clearly labelled. |


**Metrics:** billed/effective total = sum of chosen cost by currency; allocation coverage = known allocation cost / relevant cost base with signed-credit caveat; service share = service cost / compatible currency total, undefined if denominator zero.

Targets are assessment/pilot criteria, not achieved outcomes. A transparent below-target evaluation can satisfy the challenge if evidence is complete and release is not recommended. See [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [rubric](project/ASSESSMENT_RUBRIC.md).

## Suggested schedule
Session 1: download and inspect; sessions 2–3: implement minimum workflow; sessions 4–5: test/reconcile; final session: recommendation, demo and self-assessment.

## Resources
- [Sample dataset description](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/tree/main/FOCUS-1.0)
- [Data licence](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/blob/main/license.md)
- [FOCUS specification](https://focus.finops.org/focus-specification/)

## Submission
Use your own delivery repository; preserve this master. Follow [submission template](templates/FINAL_SUBMISSION.md) and [troubleshooting](resources/TROUBLESHOOTING.md). No paid service is required. This is a brief and starter pack, not a completed solution.
