# Data-readiness review — 30 December 2026

**Status:** Default data/fixture readiness checks passed on a clean local copy.

```text
OK data/raw/focus_sample.csv records: 1000
Input checks: 1 of 1 passed; format/fields/count only.
```

Additional test: exact licensed CSV contains 1,000 parsed data records.

The default source is bundled or Mettelo-authored. No separate external dataset download is required. Follow the [download guide](DOWNLOAD_GUIDE.md) and rerun the input check on your machine.

This verifies source format, expected fields and counts only, not the participant's implementation, model performance, production fitness or all software installs. Record your own hashes and scope in the source manifest.
