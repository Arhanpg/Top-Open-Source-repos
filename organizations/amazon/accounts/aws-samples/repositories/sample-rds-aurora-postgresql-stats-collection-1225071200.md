# aws-samples/sample-rds-aurora-postgresql-stats-collection

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-aurora-postgresql-stats-collection](https://github.com/aws-samples/sample-rds-aurora-postgresql-stats-collection)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-aurora-postgresql-stats-collection/blob/main/README.md)
- README blob SHA: 07d88000cd393ce25eed48c8937d999724d444cb
- README bytes captured: 37890
- README truncated at capture limit: False
- Repository ID: 1225071200
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Self-contained toolkit that collects Aurora/RDS PostgreSQL performance metrics (CloudWatch, Performance Insights, pg_stat_statements) for Well-Architected reviews.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:57:11+00:00

### Short excerpt (up to 300 words)

> ./collect-and-share.sh ┌──────────────────────────────────────────────────────────────┐ │ Customer AWS AWS CLI configured with Database credentials are retrieved

### README headings

- Database Statistics, Configuration, Performance Metrics Collection Guide
- Table of Contents
- What this does
- Architecture
- Prerequisites
- Network ACL (NACL) requirements
- Step 1: Deploy the data collection instance
- Option 1: Public subnet (SSH access)
- Option 2: Private subnet with NAT Gateway (SSM access, no SSH)
- Option 3: Private subnet with NAT Gateway - CFN creates SSM VPC endpoints to keep SSM traffic off the public internet
- Parameters
- Step 2: Access the instance for data collection
- Option 1 (Public subnet): Access via SSH
- Option 2 / Option 3 (Private subnet): Access via SSM Session Manager
- Step 3: Run database statistics and metrics collection
- Step 3.1 Enable database statistics collection
- Step 3.2 Run collection and generate reports
- Run 1 - setup only: installs cron, verifies connectivity (no data collection)
- Wait for pgsnapper-min-days worth of snapshots...
- Run 2 - collects all data + generates interactive HTML reports
- (Optional) Collect CloudWatch metrics only
- Remove a specific cluster's flag
- Or remove all registered clusters at once
- Then run non-invasive collection only
- Step 4: Share collected data with your SA
- Download the data package locally
- Then attach the data to your support case or share via your preferred secure channel
- Data collected
- Security and privacy
- PII handling

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Run 1 - setup only: installs cron, verifies connectivity (no data collection)

> ./collect-and-share.sh

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────────┐ │ Customer AWS

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security and privacy

> Database credentials are retrieved

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HTML | 2,297,006 |
| Python | 281,565 |
| Shell | 52,766 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, botocore, psycopg2-binary

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-10-27T13:19:43Z
- Last pushed: 2026-10-13T18:48:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-aurora-postgresql-stats-collection)
- [README](https://github.com/aws-samples/sample-rds-aurora-postgresql-stats-collection/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-aurora-postgresql-stats-collection/issues)
- [Releases](https://github.com/aws-samples/sample-rds-aurora-postgresql-stats-collection/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
