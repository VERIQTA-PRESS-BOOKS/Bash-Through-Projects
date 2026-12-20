# Project 07 · Automated Backup and Recovery Verification System

Open [`bin/backupctl`](bin/backupctl) and select **Raw** to copy or download it. For a project with multiple files, use the checkout described in the book so that paths and executable permissions are preserved. Keep the directory structure when copying files into your lab workspace.

## Supporting files

- [Additional commands](bin/) — [`run-backup-cycle`](bin/run-backup-cycle)
- [Modules](lib/) — [`backup.sh`](lib/backup.sh), [`common.sh`](lib/common.sh), [`manifest.sh`](lib/manifest.sh), [`restore.sh`](lib/restore.sh), [`retention.sh`](lib/retention.sh), [`verify.sh`](lib/verify.sh)
- [Configuration](config/) — [`backup.conf`](config/backup.conf)
- [Fixtures](fixtures/) — [`prepare-source.sh`](fixtures/prepare-source.sh)
- [Experiments](experiments/) — [`create-retention-fixtures.sh`](experiments/create-retention-fixtures.sh)
- [Validation](tests/) — [`test-backupctl.sh`](tests/test-backupctl.sh)
- [Sample service files](source/)

Run the book’s source-fixture preparation before validation. [`prepare-source.sh`](fixtures/prepare-source.sh) creates the empty directory used by the recovery check. Git does not store empty directories.

[All projects](../) · [Companion home](../../)
