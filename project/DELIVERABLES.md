# Deliverables specification

Create these in your delivery repository (not the master brief).

| ID | Submission path | Required contents |
| --- | --- | --- |
| D1 | data/processed/billing_clean.csv; data/metadata/SOURCE_MANIFEST.md | Typed table, source totals/periods and documented quality issues. |
| D2 | analysis/; outputs/reconciliation.csv | Editable SQL/notebook/PBIX and totals by currency and billed/effective metric. |
| D3 | outputs/dashboard.pdf; outputs/cost_drivers.csv | Interactive/editable source plus export, period, provider/service, unallocated cost and cost-driver table. |
| D4 | reports/recommendations.md | 3 evidence-linked opportunities, sensitivity assumptions, follow-up data required. |


D1: source/fixture version, rights, retrieval date/hash, observed counts, stakeholder decision and assumptions. D2: executable entry point or editable workbook with refresh/run steps and actual software versions. D3: case IDs, actual and expected results, failures, traceable evidence and reconciliations; retain full denominator. D4: 1–2 page stakeholder recommendation for Cloud finance and platform lead, measured results, limitations and next actions, demonstration.

## Submission extras
- Delivery README with setup/run instructions and D1–D4 file mapping.
- reports/final_submission.md using [template](../templates/FINAL_SUBMISSION.md).
- reports/test_report.md using [test template](../templates/TEST_RESULTS.md).
- reports/self_assessment.md with rubric evidence links.

Equivalent editable formats acceptable if mapped explicitly. Do not commit external raw data unless rights permit redistribution and Mettelo approves; use source manifest and retrieval instructions.

**Derived-data handover:** data/processed is ignored by default to avoid accidentally publishing source-derived personal or restricted data. For a small approved non-sensitive derived artefact, explicitly add it with `git add -f data/processed/<filename>` only after rights/checks; otherwise provide the manifest, schema, small permitted example and reproducible processing command instead. Do not force-add an entire raw or processed directory.

## Exact submission evidence

Use the [output contract](../templates/OUTPUT_CONTRACT.md) and blank CSV headers. Reconcile billed and effective totals separately to ≤0.01 per currency, explain exclusions, preserve negative charges; 5 source rows traced; no cross-currency sum or full-enterprise claim; savings scenarios explicitly hypothetical.
