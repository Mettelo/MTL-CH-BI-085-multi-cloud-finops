# Data dictionary — initial contract

**Grain and source:** FOCUS 1.0 anonymised billing sample; real data anonymised by publisher, not complete enterprise spend.

**Expected fields:** ProviderName, BillingCurrency, BilledCost, EffectiveCost, BillingPeriodStart, ChargePeriodStart, ServiceName, ServiceCategory, ChargeCategory, ResourceId, SubAccountId, Tags; check actual null representation and numeric precision.

## Field-level reference

ProviderName/ServiceName/ServiceCategory: billing dimensions; BillingCurrency: currency code; BilledCost/EffectiveCost: separate signed decimal metrics; BillingPeriodStart/ChargePeriodStart: scope dates; ChargeCategory: category; ResourceId/SubAccountId: text IDs; Tags: allocation info, missing≠waste.

Confirm the actual source columns and types. Complete this table for every required and derived field before implementation.

| Observed field | Meaning / unit | Source type | Working type | Null / unknown rule | Key / join role | Non-sensitive example |
|---|---|---|---|---|---|---|
| | | | | | | |

Profile counts, unique keys, missingness, unexpected types and exclusions. Distinguish source baseline exceptions from injected defects. Test oracle fields are never model inputs. See [metric definitions](../project/ACCEPTANCE_CRITERIA.md).
