# Start here — participant checklist

## 1. Input setup
Clone the repository or use Code → Download ZIP and extract. Open terminal in folder containing README.md. All default data available locally in this repository after clone/ZIP or local preparation. No external data download needed.

| Required file | Format | Minimum input count/check |
| --- | --- | --- |
| data/raw/focus_sample.csv | csv | 1000 |


Optional Python 3.11+ standard-library helper: `python scripts/check_inputs.py --prepare`. No packages required for this input check. It opens inputs, checks required fields/counts and prints SHA-256; never overwrites. Non-coding participants can inspect files manually. A failed input check is a blocker; follow [download guide](../data/DOWNLOAD_GUIDE.md). Complete source manifest, including licence and actual counts. **Recommended offline route:** [bundled exact FOCUS CSV](samples/publisher/focus_sample.csv), [licence and provenance](samples/publisher/README.md). Run --prepare or copy CSV to data/raw/focus_sample.csv. 1,000 records + header; no external transfer needed.


## 2. Work sequence
Use exact bundled 1,000-record sample. Profile currency, charge categories, periods, duplicate/missing values. Treat billed/effective cost separately using decimal precision; retain credits. Build provider/service top five per currency/cost basis, allocation coverage, period filter and 3 evidence-based opportunities. Reconcile first; then create an editable dashboard or HTML report.

## 3. Deliver evidence
[Detailed deliverables](DELIVERABLES.md), [exact output contract](../templates/OUTPUT_CONTRACT.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md). Submit editable work and actual test results, not just screenshots or empty templates. Record errors, never invent results.

## 4. Completion gate
Reconcile billed and effective totals separately to ≤0.01 per currency, explain exclusions, preserve negative charges; 5 source rows traced; no cross-currency sum or full-enterprise claim; savings scenarios explicitly hypothetical.

[Assessment rubric](ASSESSMENT_RUBRIC.md). Honest below-pilot outcomes may complete the evaluation; unresolved input, mandatory safety and reproducibility failures cannot count as passes.
