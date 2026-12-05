# aws-samples/glue-partman-archive-restore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/glue-partman-archive-restore](https://github.com/aws-samples/glue-partman-archive-restore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/glue-partman-archive-restore/blob/main/README.md)
- README blob SHA: f009ff9920eed1f567ae1c53eb99553d624e1a06
- README bytes captured: 16029
- README truncated at capture limit: False
- Repository ID: 650653475
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:00:49+00:00

### Short excerpt (up to 300 words)

> python -m venv venv python -m venv venv This repo demonstrates an

### README headings

- Archive and Purge Data for Amazon RDS for PostgreSQL with PostgreSQL Compatibility using pg_partman and Amazon S3 and AWS Glue automation
- Archiecture Diagram
- Amazon Cloud Development Kit (CDK)
- 1. Deploy the application
- 1.1 Prerequisite
- 1.2 Clone this repo to a new folder
- 1.3 Create a virtual environment and install the project dependencies (adjust path for mac and linux)
- 1.4 Deploy the CDK stacks to your AWS account
- 2. Populate and configure the test data
- 2.1 Obtain a Cloud9 Terminal
- 2.2 Install PostgreSQL client to the Cloud9 environment
- 2.3 Log into the Postgres database
- 2.4 Setup Partman and the AWS_S3 extensions
- 2.5 Clone the test data and upload it into the database
- 2.6 Set up Partman and create the partition tables
- 2.7 Prepare some data for a partition that will go cold
- 3. Run the Maintain and Archive Glue Workflow to automatically maintain the partitions and archive the cold data to S3
- 3.1 Log into the AWS Console and search for and select AWS Glue
- 3.2 When the workflow completes, review the individual job runs
- 3.3 Review the archive data in the S3 bucket
- 3.4 Review the database tables using Cloud9
- 4. Run the Restore Glue Workflow to restore the partition table from S3
- 4.1 In the AWS Console, search for Glue and select AWS Glue
- 4.2 Click Run workflow, and observe the history as it runs
- 4.3 Review that the database table was restored and data populated from the S3 archive
- 5. Cleanup
- 5.1 Delete Cloud9 instance
- 5.2 Destroy the stacks
- 6. Credit

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1.3 Create a virtual environment and install the project dependencies (adjust path for mac and linux)

> python -m venv venv

### Technology and requirements: 1.3 Create a virtual environment and install the project dependencies (adjust path for mac and linux)

> python -m venv venv

### Limitations and security: Archive and Purge Data for Amazon RDS for PostgreSQL with PostgreSQL Compatibility using pg_partman and Amazon S3 and AWS Glue automation

> This repo demonstrates an

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 32,536 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: attrs, aws-cdk-lib, aws-cdk.asset-awscli-v1, aws-cdk.asset-kubectl-v20, aws-cdk.asset-node-proxy-agent-v5, cattrs, cdk-nag, constructs, importlib-resources, jsii, publication, python-dateutil, six, typeguard, typing_extensions

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2025-11-05T13:28:51Z
- Last pushed: 2026-04-13T18:21:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/glue-partman-archive-restore)
- [README](https://github.com/aws-samples/glue-partman-archive-restore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/glue-partman-archive-restore/issues)
- [Releases](https://github.com/aws-samples/glue-partman-archive-restore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
