# Data acquisition

**Start with [Download and access guide](DOWNLOAD_GUIDE.md)** for file-specific steps, alternative routes and checks.

FOCUS 1.0 anonymised billing sample; real data anonymised by publisher, not complete enterprise spend.

- [FOCUS 1.0 sample CSV (1,000 lines)](https://raw.githubusercontent.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/main/FOCUS-1.0/focus_sample.csv) — [alternative](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/blob/main/FOCUS-1.0/focus_sample.csv); filename data/raw/focus_sample.csv.



**Required fields:** ProviderName, BillingCurrency, BilledCost, EffectiveCost, BillingPeriodStart, ChargePeriodStart, ServiceName, ServiceCategory, ChargeCategory, ResourceId, SubAccountId, Tags; check actual null representation and numeric precision.

Keep originals under raw/ and working results under processed/. See [dictionary](DATA_DICTIONARY.md), [source register](SOURCE_REGISTER.md) and [manifest](metadata/SOURCE_MANIFEST.md). Use supplied fixture labels only for evaluation. No real client information. External files not bundled unless listed.

## Default licensed local source

**Recommended offline route:** [bundled exact FOCUS CSV](samples/publisher/focus_sample.csv), [licence and provenance](samples/publisher/README.md). Run --prepare or copy CSV to data/raw/focus_sample.csv. 1,000 records + header; no external transfer needed.

