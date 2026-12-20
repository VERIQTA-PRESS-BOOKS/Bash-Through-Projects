# Bash Through Projects

Official companion to *Bash Through Projects — Implementation and Engineering Experience*, first edition, by Ann Ogechi Felix. Published by VERIQTA PRESS.

Use this repository alongside the book to find the Bash scripts, configuration files, sample data, and tests for all fifteen projects. The book guides you through each build, from lab setup and a successful first run through failure recovery and cleanup.

## Start here

1. **Prepare your lab.** Follow *Preparing the Engineering Laboratory* in the book. Use the documented Ubuntu 24.04 LTS environment and check the prerequisites for your project.
2. **Open your project below.** The project name takes you to its file index. The filename opens its main script or library. Select **Raw** on a file page to copy or download its contents.
3. **Use the edition checkout for the walkthrough.** Follow *Working with the Companion Repository* in the book and check out the revision printed there. Keep the reference checkout separate from your lab workspace. If the book asks you to copy files, preserve their relative paths and executable permissions.
4. **Build and verify in the book’s order.** Save each listing under the filename given in the walkthrough. Generate any required fixtures before running the tests. Compare your results with the expected output and exit status in the book, then follow its cleanup steps.

## Choose a project

### Part I · Foundational Automation Engineering

- **01** [Linux System Information Collector](projects/project-01/) · [`collect-system-info.sh`](projects/project-01/collect-system-info.sh)
- **02** [Interactive Configuration Generator](projects/project-02/) · [`generate-config.sh`](projects/project-02/generate-config.sh)
- **03** [Disk Usage Monitoring and Alerting Tool](projects/project-03/) · [`disk-monitor.sh`](projects/project-03/disk-monitor.sh)
- **04** [Automated Batch File Processing Utility](projects/project-04/) · [`batch-processor.sh`](projects/project-04/batch-processor.sh)

### Part II · Professional Automation Systems

- **05** [Reusable Bash Logging Library](projects/project-05/) · [`lib/logger.sh`](projects/project-05/lib/logger.sh)
- **06** [Professional Command-Line Application](projects/project-06/) · [`bin/opsctl`](projects/project-06/bin/opsctl)
- **07** [Automated Backup and Recovery Verification System](projects/project-07/) · [`bin/backupctl`](projects/project-07/bin/backupctl)
- **08** [Application Log Analysis Engine](projects/project-08/) · [`bin/logctl`](projects/project-08/bin/logctl)

### Part III · Advanced Infrastructure and Production Automation

- **09** [Concurrent Task Execution Manager](projects/project-09/) · [`bin/taskctl`](projects/project-09/bin/taskctl)
- **10** [Configuration Validation and Compliance Tool](projects/project-10/) · [`bin/configctl`](projects/project-10/bin/configctl)
- **11** [Automated Bash Testing Framework](projects/project-11/) · [`bin/testctl`](projects/project-11/bin/testctl)
- **12** [Linux Server Health Assessment System](projects/project-12/) · [`bin/healthctl`](projects/project-12/bin/healthctl)
- **13** [Remote Server Inventory and Audit System](projects/project-13/) · [`bin/auditctl`](projects/project-13/bin/auditctl)
- **14** [API Health Monitoring and Reporting System](projects/project-14/) · [`bin/apimon`](projects/project-14/bin/apimon)
- **15** [CI/CD Deployment Verification and Rollback System](projects/project-15/) · [`bin/deployctl`](projects/project-15/bin/deployctl)

## License

Copyright © 2027 Ann Ogechi Felix. All rights reserved. The [companion license](LICENSE) permits authorized readers to run the supplied files as provided for private study. Modification, redistribution, and resale require written permission. The book is governed by its own copyright notice.
