# aws-samples/sample-rds-mysql-audit-serverless-solution

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-mysql-audit-serverless-solution](https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution/blob/main/README.md)
- README blob SHA: 601fd7eced0098d9c2f91057dc504529ec7e6c7f
- README bytes captured: 11721
- README truncated at capture limit: False
- Repository ID: 1213059848
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless solution for collecting, storing, and querying audit logs from Amazon Aurora MySQL and Amazon RDS for MySQL.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:01:59+00:00

### Short excerpt (up to 300 words)

> **Multi-database support** — Aurora git clone https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution.git cd ┌──────────────┐ cron(daily) ┌───────────────-────┐ │ Python 3.12+ AWS CDK See CONTRIBUTING for more

### README headings

- RDS MySQL Audit Serverless Solution
- Features
- Architecture
- Supported Database Types
- Prerequisites
- Quick Start
- Set up virtual environment
- Copy from cdk.context.json.example and edit cdk.context.json with your settings (at minimum: s3_bucket_name, region)
- Bootstrap CDK (first time only)
- Deploy
- Configuration
- Deployed Resources
- Querying Audit Logs with Athena
- Cluster Config File Format
- S3 Path Structure
- Key Design Decisions
- Project Structure
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Multi-database support** — Aurora

### Getting started and usage: Quick Start

> git clone https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution.git cd

### Architecture and design: Architecture

> ┌──────────────┐ cron(daily) ┌───────────────-────┐ │

### Technology and requirements: Prerequisites

> Python 3.12+ AWS CDK

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 72,913 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-09-22T10:23:37Z
- Last pushed: 2026-06-26T09:41:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution)
- [README](https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution/issues)
- [Releases](https://github.com/aws-samples/sample-rds-mysql-audit-serverless-solution/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
