# Project 13 · Remote Server Inventory and Audit System

Open [`bin/auditctl`](bin/auditctl) and select **Raw** to copy or download it. For a project with multiple files, use the checkout described in the book so that paths and executable permissions are preserved. Keep the directory structure when copying files into your lab workspace.

## Supporting files

- [Modules](lib/) — [`common.sh`](lib/common.sh), [`evaluation.sh`](lib/evaluation.sh), [`report.sh`](lib/report.sh), [`transport.sh`](lib/transport.sh), [`validation.sh`](lib/validation.sh), [`worker.sh`](lib/worker.sh)
- [Configuration](config/) — [`policy.json`](config/policy.json), [`servers.json`](config/servers.json)
- [Fixtures](fixtures/) — [`create-fixtures.sh`](fixtures/create-fixtures.sh)
- [Experiments](experiments/) — [`consume-audit.sh`](experiments/consume-audit.sh)
- [Validation](tests/) — [`test-auditctl.sh`](tests/test-auditctl.sh)
- [Remote collector](remote/) — [`collect-inventory.sh`](remote/collect-inventory.sh)

Run the book’s fixture generation step before using the fixture-only audit suite.

[All projects](../) · [Companion home](../../)
