# Acceptance criteria

| ID | Acceptance evidence |
| --- | --- |
| AC1 | Billed and effective cost reconcile separately to raw values per currency to ≤0.01 rounding difference; never sum currencies. |
| AC2 | All rows retained or exceptions explicitly reconciled; negative charges and missing tags handled. |
| AC3 | Five source rows traced to aggregation; dashboard labels sample coverage, currency and cost basis. |
| AC4 | No claim of realised savings or full enterprise billing from sample; hypothetical reduction clearly labelled. |


## Metric contract
billed/effective total = sum of chosen cost by currency; allocation coverage = known allocation cost / relevant cost base with signed-credit caveat; service share = service cost / compatible currency total, undefined if denominator zero.

## Procedure
1. Freeze scope and expected results before scoring. Do not feed reference answers to model/validator.
2. Execute every required case, record failure/time-out and keep full denominator.
3. Independently inspect at least five applicable source/fixture checks. For a workbook trace evidence to original input.
4. Save actual vs expected, pass/fail, evidence path and reason using [test template](../templates/TEST_RESULTS.md).
5. Clean rerun representative cases; report actual command, date and outcome. No fabricated pass.

A below-threshold model can be an honest completed evaluation; do not recommend release if target fails. Mandatory safety/source/reproducibility failures are incomplete until resolved.

## Participant completion gate

Reconcile billed and effective totals separately to ≤0.01 per currency, explain exclusions, preserve negative charges; 5 source rows traced; no cross-currency sum or full-enterprise claim; savings scenarios explicitly hypothetical.

Validate the [output contract](../templates/OUTPUT_CONTRACT.md). Pilot targets are decision rules, not achieved results. Retain full failure denominators.
