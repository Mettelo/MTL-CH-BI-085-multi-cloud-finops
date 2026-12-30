# Download and access guide

Start here before implementation. Source links are publisher-listed or constructed from official documented API queries. Not every binary/API endpoint has been end-to-end downloaded by Mettelo; open and check actual inputs before commencing.

## Recommended acquisition and readiness

[Latest data-readiness review](READINESS_STATUS.md) — verified checks and outstanding external transfer status.

**Recommended offline route:** [bundled exact FOCUS CSV](samples/publisher/focus_sample.csv), [licence and provenance](samples/publisher/README.md). Run --prepare or copy CSV to data/raw/focus_sample.csv. 1,000 records + header; no external transfer needed.

All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed. Run `python scripts/check_inputs.py --prepare` from repository root. The optional helper checks format, field names, minimum record counts and hashes without overwriting. --download attempts only the listed official endpoints and does not certify availability. --prepare copies/builds local publisher inputs. See [participant checklist](../project/PARTICIPANT_CHECKLIST.md). When actual source cannot open, stop and use documented publisher alternatives.

## Required inputs
FOCUS 1.0 anonymised billing sample; real data anonymised by publisher, not complete enterprise spend.



### FOCUS 1.0 sample CSV (1,000 lines)

[Direct download or API](https://raw.githubusercontent.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/main/FOCUS-1.0/focus_sample.csv) · [Alternative official route](https://github.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/blob/main/FOCUS-1.0/focus_sample.csv)

On GitHub file page click Download raw file. Optional 10,000-line focus_sample_10000.csv in same folder; use one sample consistently.

Save to `data/raw/focus_sample.csv`. Browser text response: save actual file, not a web page. In repository root run:

```sh
curl -L --fail --retry 3 "https://raw.githubusercontent.com/FinOps-Open-Cost-and-Usage-Spec/FOCUS-Sample-Data/main/FOCUS-1.0/focus_sample.csv" -o "data/raw/focus_sample.csv"
```

On Windows use `curl.exe`. Rights: CC BY 4.0; attribution to FinOps Foundation FOCUS Sample Data; preserve source/changes.


## Where to go and what to do
1. Create `data/raw/` and `data/processed/` locally if missing. Download each required file using the exact route above; do not download an entire national dataset or repository unnecessarily. If an official ZIP is offered, extract it locally before opening files.
2. Check content: CSV → spreadsheet or Python csv reader; JSON → JSON parser, JSONL → one JSON object per line; SQLite → DB Browser or Python sqlite3, confirm schema. If file contains HTML or login/error screen, retry the alternative publisher route. For GitHub text files select Download raw file.
3. If the direct URL fails use the indicated publisher route with the same release, date, fields and scope; never silently substitute unrelated or differently dated data. Verify byte size, actual extension and first five records (or fixture entries).
4. Record source URL, acquisition date, exact source edition, filename, bytes, SHA-256, rights, observed counts and baseline anomalies in [source manifest](metadata/SOURCE_MANIFEST.md). Windows: `Get-FileHash path -Algorithm SHA256`; macOS/Linux: `shasum -a 256 path`.
5. **First successful checkpoint:** Open focus_sample.csv; locate ProviderName, BillingCurrency, BilledCost and EffectiveCost. Sum one currency independently before any grouping.

**Fields to inspect:** ProviderName, BillingCurrency, BilledCost, EffectiveCost, BillingPeriodStart, ChargePeriodStart, ServiceName, ServiceCategory, ChargeCategory, ResourceId, SubAccountId, Tags; check actual null representation and numeric precision.

If all official routes fail, stop and report exact source/filename, URL, error, date and attempts to Mettelo. Do not invent data or claim success. See [troubleshooting](../resources/TROUBLESHOOTING.md).

## Reuse and attribution
- FOCUS 1.0 sample CSV (1,000 lines): CC BY 4.0; attribution to FinOps Foundation FOCUS Sample Data; preserve source/changes.
Do not publish full external raw datasets or model weights without verified licence and approval. Keep synthetic data clearly identified. Model/tool licensing is separate from data rights. See [source register](SOURCE_REGISTER.md).
