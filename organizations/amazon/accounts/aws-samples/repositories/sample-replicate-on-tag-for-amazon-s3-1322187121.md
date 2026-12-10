# aws-samples/sample-replicate-on-tag-for-amazon-s3

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-replicate-on-tag-for-amazon-s3](https://github.com/aws-samples/sample-replicate-on-tag-for-amazon-s3)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-replicate-on-tag-for-amazon-s3/blob/main/README.md)
- README blob SHA: b36c3610b8dda7d47211b34ee0e4440b891b87ca
- README bytes captured: 40755
- README truncated at capture limit: False
- Repository ID: 1322187121
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A source-side Solution that reads tagging operations from the Amazon S3 Metadata journal and replicates newly tagged objects using S3 Batch Replication

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:15:59+00:00

### Short excerpt (up to 300 words)

> Complete the Prerequisites, then One Lambda function, on Per source account and

### README headings

- Automatic replication after tagging for Amazon S3
- Documentation
- How It Works
- Prerequisites
- Getting Started
- Parameters
- Configuration
- Completion Reporting
- Deleted-Version Filtering
- Objects That Are Not Replicated
- Repeat Tagging
- Bounded Concurrent Jobs per Bucket
- Journal Start Point
- Backfilling After a Replication-Rule Change
- Monitoring
- CloudWatch metrics
- Run failure alerts
- Batch job failure alerts
- Diagnosing task failures
- A bucket replicates nothing and raises no alarm
- Checkpoint and Recovery
- Cost
- Hardening Options
- Required AWS Permissions
- Upgrading
- Development
- Author

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> Complete the Prerequisites, then

### Architecture and design: How It Works

> One Lambda function, on

### Technology and requirements: Prerequisites

> Per source account and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,337,401 |
| Shell | 4,329 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: PyYAML, boto3, hypothesis, moto, pytest, pytest-cov, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-23T08:23:18Z
- Last pushed: 2026-11-19T19:52:55Z
- Topics: replication, s3, s3-buckets, s3-replication, s3-tables

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-replicate-on-tag-for-amazon-s3)
- [README](https://github.com/aws-samples/sample-replicate-on-tag-for-amazon-s3/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-replicate-on-tag-for-amazon-s3/issues)
- [Releases](https://github.com/aws-samples/sample-replicate-on-tag-for-amazon-s3/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
