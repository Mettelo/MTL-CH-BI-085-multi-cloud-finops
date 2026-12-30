# Requirements

Which services and unallocated costs deserve further review, and what data is needed before claiming savings?

## Functional
- FR1: Download sample and check column headers; profile currency, charge categories, billing periods, nulls and duplicates. Retain credit/negative costs rather than dropping them.
- FR2: Create typed working table; preserve billed and effective cost separately using decimal/currency-safe precision. Parse Tags only if valid; missing tags remain unallocated, not categorised as waste.
- FR3: Build billing-currency filter and aggregates by provider, service and period within compatible scope. Reconcile to source totals; distinguish sample period coverage by provider.
- FR4: Identify top 5 service/provider cost drivers and unallocated spend by currency; review candidates for investigation, not asserted savings. Evaluate one explicit hypothetical percentage reduction with sensitivity and label it illustrative.
- FR5: Produce dashboard or reproducible HTML report, reconciled tables and recommendations; cite FOCUS definitions.

## Non-functional
- Free/local tooling; versioned source/config and repeatable execution.
- Immutable inputs; source lineage, counts, rights, scope and unknowns recorded.
- Appropriate privacy, security and safety boundary in brief; no secrets or production access.
- Editable implementation and stakeholder-friendly outputs with dates/units; no screenshots-only submission.
- Do not fabricate results, remove failed tests or conflate release targets with actual results.

## Acceptance
| ID | Acceptance evidence |
| --- | --- |
| AC1 | Billed and effective cost reconcile separately to raw values per currency to ≤0.01 rounding difference; never sum currencies. |
| AC2 | All rows retained or exceptions explicitly reconciled; negative charges and missing tags handled. |
| AC3 | Five source rows traced to aggregation; dashboard labels sample coverage, currency and cost basis. |
| AC4 | No claim of realised savings or full enterprise billing from sample; hypothetical reduction clearly labelled. |

