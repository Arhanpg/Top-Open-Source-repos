# aws-samples/sample-s3-tables-data-replication

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-s3-tables-data-replication](https://github.com/aws-samples/sample-s3-tables-data-replication)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-s3-tables-data-replication/blob/main/README.md)
- README blob SHA: 9d2f1567117c6a01ce837b20e7a26425ade66e73
- README bytes captured: 29016
- README truncated at capture limit: False
- Repository ID: 1406285671
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:35:36+00:00

### Short excerpt (up to 300 words)

> All three flows run AWS CLI v2 configured **Database password is supplied

### README headings

- Amazon S3 Table Buckets Data Replication Samples
- Flows
- Architecture
- Prerequisites
- Quick Start (Full Deployment)
- 1. One-time account setup (DMS role, Lake Formation, S3 Tables catalog, Python venv)
- 2. Deploy shared infrastructure (VPC, S3 Table Bucket, error bucket)
- 3. Deploy each flow
- Flows 2 and 3 require a DB master password (no default is shipped).
- Set it once in your shell; deploy.sh fails fast if it is missing.
- Flow 1: DynamoDB → Glue Zero-ETL (~5 min deploy, ~15 min for initial export)
- Flow 2: Aurora PG → DMS → Kinesis → Firehose (~20 min deploy)
- Flow 3: DocumentDB → Lambda → Firehose (~15 min deploy)
- Step-by-Step Manual Deployment
- Step 0: Pre-Flight Setup (once per account)
- Step 1: Shared Infrastructure
- Step 2: Flow 1 — DynamoDB → Glue Zero-ETL → S3 Tables
- Deploy DynamoDB table + IAM role, configure Glue integration
- Load 2,000 sample orders
- Step 3: Flow 2 — Aurora PostgreSQL → DMS → Kinesis → Firehose → S3 Tables
- Deploy Aurora, DMS, Kinesis, load data, sync schema, create Firehose, start DMS
- Step 4: Flow 3 — DocumentDB → Lambda → Firehose → S3 Tables
- Deploy DocumentDB, Lambda, create Firehose
- Load 2,000 sample products (uses temporary Lambda in VPC)
- Step 5: Verify Data
- Set these once to match the region you deployed into.
- Check Flow 1 integration status
- Flow 1 (find the zetl_ namespace first)
- Flow 2
- Flow 3

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> All three flows run

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

### Limitations and security: Security Notes

> **Database password is supplied

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 64,730 |
| Shell | 38,003 |
| Python | 20,307 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-05T19:39:55Z
- Last pushed: 2026-10-05T19:35:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-s3-tables-data-replication)
- [README](https://github.com/aws-samples/sample-s3-tables-data-replication/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-s3-tables-data-replication/issues)
- [Releases](https://github.com/aws-samples/sample-s3-tables-data-replication/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
