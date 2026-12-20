# Project 12 · Linux Server Health Assessment System

Open [`bin/healthctl`](bin/healthctl) and select **Raw** to copy or download it. For a project with multiple files, use the checkout described in the book so that paths and executable permissions are preserved. Keep the directory structure when copying files into your lab workspace.

## Supporting files

- [Additional commands](bin/) — [`scheduled-assessment`](bin/scheduled-assessment)
- [Modules](lib/) — [`common.sh`](lib/common.sh), [`cpu.sh`](lib/cpu.sh), [`memory.sh`](lib/memory.sh), [`policy.sh`](lib/policy.sh), [`pressure.sh`](lib/pressure.sh), [`processes.sh`](lib/processes.sh), [`provider.sh`](lib/provider.sh), [`report.sh`](lib/report.sh), [`services.sh`](lib/services.sh), [`storage.sh`](lib/storage.sh)
- [Configuration](config/) — [`default.json`](config/default.json)
- [Fixtures](fixtures/) — [`create-fixtures.sh`](fixtures/create-fixtures.sh)
- [Experiments](experiments/) — [`consume-health.sh`](experiments/consume-health.sh)
- [Validation](tests/) — [`test-healthctl.sh`](tests/test-healthctl.sh)

Run the book’s fixture generation step before using the lab assessment suite.

[All projects](../) · [Companion home](../../)
