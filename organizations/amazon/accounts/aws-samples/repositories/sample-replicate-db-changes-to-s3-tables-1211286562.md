# aws-samples/sample-replicate-db-changes-to-s3-tables

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-replicate-db-changes-to-s3-tables](https://github.com/aws-samples/sample-replicate-db-changes-to-s3-tables)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-replicate-db-changes-to-s3-tables/blob/main/README.md)
- README blob SHA: 173b84d7937ae8304adee887381c9b70743501b7
- README bytes captured: 7338
- README truncated at capture limit: False
- Repository ID: 1211286562
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Replicate row-level changes from Amazon RDS to Apache Iceberg tables in Amazon S3 Tables using AWS DMS, Amazon Kinesis Data Streams, and Amazon Data Firehose. Includes AWS CDK infrastructure and a reusable Lambda function for multi-table CDC routing.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:15:35+00:00

### Short excerpt (up to 300 words)

> A fully managed CDC 1. **RDS for SQL AWS account with S3 See the blog post

### README headings

- Replicate database changes to Amazon S3 Tables using AWS DMS, Amazon Kinesis Data Streams, and Amazon Data Firehose
- Overview
- How it works
- Prerequisites
- Deployment
- Step 1: Create databases and tables
- Step 2: Configure and deploy
- Step 3: Enable S3 Tables integration with Lake Formation
- Edit scripts/setup-lakeformation-grants.sh and replace <your-region>,
- <your-account-id>, and <your-s3-table-bucket-name> with your values.
- Step 4: Deploy Firehose and start replication
- Test connections
- Start replication
- DMS event transformation
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> A fully managed CDC

### Architecture and design: How it works

> 1. **RDS for SQL

### Technology and requirements: Prerequisites

> AWS account with S3

### Limitations and security: Security

> See the blog post

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 23,221 |
| TSQL | 10,504 |
| JavaScript | 3,600 |
| Shell | 3,144 |
| Python | 3,087 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-06T13:04:23Z
- Last pushed: 2026-05-22T05:33:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-replicate-db-changes-to-s3-tables)
- [README](https://github.com/aws-samples/sample-replicate-db-changes-to-s3-tables/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-replicate-db-changes-to-s3-tables/issues)
- [Releases](https://github.com/aws-samples/sample-replicate-db-changes-to-s3-tables/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
