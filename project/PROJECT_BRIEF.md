# Project brief

## Business problem
Billing statements have different dimensions, pricing and periods. An operations lead needs to understand expenditure and allocation, without mistaking a small sample or estimated savings for enterprise totals.

**Scenario:** A simulated multi-cloud organisation. **Decision owner:** Cloud finance and platform lead. Fictional professional assignment, not a live commission.

## Decision
Which services and unallocated costs deserve further review, and what data is needed before claiming savings?

## Scope
FinOps Foundation FOCUS 1.0 1,000-line anonymised sample, optional 10,000 rows if hardware permits. Analyse only observed records and observed currencies, providers and periods. Not live cloud cost management.

**Delivery window:** 5–7 days (8–14 hours)

## Work packages
1. Download sample and check column headers; profile currency, charge categories, billing periods, nulls and duplicates. Retain credit/negative costs rather than dropping them.
2. Create typed working table; preserve billed and effective cost separately using decimal/currency-safe precision. Parse Tags only if valid; missing tags remain unallocated, not categorised as waste.
3. Build billing-currency filter and aggregates by provider, service and period within compatible scope. Reconcile to source totals; distinguish sample period coverage by provider.
4. Identify top 5 service/provider cost drivers and unallocated spend by currency; review candidates for investigation, not asserted savings. Evaluate one explicit hypothetical percentage reduction with sensitivity and label it illustrative.
5. Produce dashboard or reproducible HTML report, reconciled tables and recommendations; cite FOCUS definitions.

## Outputs
| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/billing_clean.csv; data/metadata/SOURCE_MANIFEST.md | Typed table, source totals/periods and documented quality issues. |
| D2 | analysis/; outputs/reconciliation.csv | Editable SQL/notebook/PBIX and totals by currency and billed/effective metric. |
| D3 | outputs/dashboard.pdf; outputs/cost_drivers.csv | Interactive/editable source plus export, period, provider/service, unallocated cost and cost-driver table. |
| D4 | reports/recommendations.md | 3 evidence-linked opportunities, sensitivity assumptions, follow-up data required. |


Out of scope: production deployment, unrelated analysis, paid services, real confidential or personal data, unsupported claims. See [acceptance](ACCEPTANCE_CRITERIA.md). A negative result is valid if honestly evidenced and release is deferred where required.
