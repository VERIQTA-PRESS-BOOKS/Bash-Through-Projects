# Project 08 · Application Log Analysis Engine

Open [`bin/logctl`](bin/logctl) and select **Raw** to copy or download it. For a project with multiple files, use the checkout described in the book so that paths and executable permissions are preserved. Keep the directory structure when copying files into your lab workspace.

## Supporting files

- [Additional commands](bin/) — [`run-log-analysis`](bin/run-log-analysis)
- [Modules](lib/) — [`analysis.jq`](lib/analysis.jq), [`common.sh`](lib/common.sh), [`filter.jq`](lib/filter.jq), [`ingest.sh`](lib/ingest.sh), [`normalize.jq`](lib/normalize.jq)
- [Configuration](config/) — [`thresholds.json`](config/thresholds.json)
- [Fixtures](fixtures/) — [`generate-fixtures.sh`](fixtures/generate-fixtures.sh)
- [Validation](tests/) — [`test-logctl.sh`](tests/test-logctl.sh)

Generate the test datasets using the book’s fixture step before running the validation script.

[All projects](../) · [Companion home](../../)
