# Project 14 · API Health Monitoring and Reporting System

Open [`bin/apimon`](bin/apimon) and select **Raw** to copy or download it. For a project with multiple files, use the checkout described in the book so that paths and executable permissions are preserved. Keep the directory structure when copying files into your lab workspace.

## Supporting files

- [Additional commands](bin/) — [`compare-reports`](bin/compare-reports), [`scheduled-monitor`](bin/scheduled-monitor)
- [Modules](lib/) — [`assessment.sh`](lib/assessment.sh), [`common.sh`](lib/common.sh), [`controller.sh`](lib/controller.sh), [`report.sh`](lib/report.sh), [`request.sh`](lib/request.sh), [`validation.sh`](lib/validation.sh), [`worker.sh`](lib/worker.sh)
- [Configuration](config/) — [`endpoints.json`](config/endpoints.json)
- [Fixtures](fixtures/) — [`api-server.py`](fixtures/api-server.py)
- [Experiments](experiments/) — [`consume-monitoring.sh`](experiments/consume-monitoring.sh), [`worker-failure.sh`](experiments/worker-failure.sh)
- [Validation](tests/) — [`test-apimon.sh`](tests/test-apimon.sh)

Start the loopback fixture server as directed in the book before running the validation script.

[All projects](../) · [Companion home](../../)
