# Project 15 · CI/CD Deployment Verification and Rollback System

Open [`bin/deployctl`](bin/deployctl) and select **Raw** to copy or download it. For a project with multiple files, use the checkout described in the book so that paths and executable permissions are preserved. Keep the directory structure when copying files into your lab workspace.

## Supporting files

- [Additional commands](bin/) — [`build-release`](bin/build-release)
- [Modules](lib/) — [`artifact.sh`](lib/artifact.sh), [`common.sh`](lib/common.sh), [`deployment.sh`](lib/deployment.sh), [`service.sh`](lib/service.sh), [`verification.sh`](lib/verification.sh)
- [Configuration](config/) — [`deployment.json`](config/deployment.json)
- [Fixtures](fixtures/) — [`create-releases.sh`](fixtures/create-releases.sh)
- [Validation](tests/) — [`test-deployctl.sh`](tests/test-deployctl.sh)
- [Lab application](application/) — [`server.py`](application/server.py)

Prepare the release fixtures in the book’s disposable lab before running the deployment validation script.

[All projects](../) · [Companion home](../../)
