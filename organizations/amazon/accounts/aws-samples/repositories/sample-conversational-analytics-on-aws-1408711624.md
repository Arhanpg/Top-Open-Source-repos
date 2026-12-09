# aws-samples/sample-conversational-analytics-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-conversational-analytics-on-aws](https://github.com/aws-samples/sample-conversational-analytics-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-conversational-analytics-on-aws/blob/main/README.md)
- README blob SHA: 92d3c0917d1495739f911fd5f2dc854f8bd03821
- README bytes captured: 28926
- README truncated at capture limit: False
- Repository ID: 1408711624
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Conversational analytics with Amazon Quick on an Amazon S3, AWS Glue and Amazon Athena lakehouse. AWS CDK (Python) deploys Q Topics and a custom chat agent over synthetic card-payments data with embedded patterns you can test against.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:33:36+00:00

### Short excerpt (up to 300 words)

> uv sync --frozen Amounts are stored as **An AWS account** where See CONTRIBUTING for more

### README headings

- Conversational Analytics on AWS
- Prerequisites
- Cost
- Quick Start
- Install the exact dependency versions pinned in uv.lock
- Set up your environment
- Edit .env.<name> with your AWS account details
- Deployment
- Phase 1: Infrastructure
- Phase 2: Generate and load data
- Generate synthetic data (tiers: S ~30s default, M ~5min, L ~30min+)
- Upload to S3
- Create Athena tables and repair partitions
- Optional: verify tables and embedded patterns
- Phase 3: QuickSight DataSets and Q Topics
- Phase 4: Chat agent (optional)
- Phase 5: Analysis (optional)
- Demo Scenarios
- 1. Tokenization timing
- 2. Chargeback root cause
- 3. Best-customer spending
- 4. Card delivery
- 5. Christmas campaign
- 6. User profiling
- Tips for a Good Demo
- Data Model
- Key enums
- Design notes
- Q Topics
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the exact dependency versions pinned in uv.lock

> uv sync --frozen

### Architecture and design: Design notes

> Amounts are stored as

### Technology and requirements: Prerequisites

> **An AWS account** where

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 306,073 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs, faker, pandas, pyarrow, python-dotenv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-24T10:04:40Z
- Last pushed: 2026-10-07T12:39:29Z
- Topics: amazon-athena, amazon-quick, amazon-quicksight, amazon-s3, aws-cdk, aws-glue, conversational-analytics, generative-ai, python, semantic-layer, synthetic-data

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-conversational-analytics-on-aws)
- [README](https://github.com/aws-samples/sample-conversational-analytics-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-conversational-analytics-on-aws/issues)
- [Releases](https://github.com/aws-samples/sample-conversational-analytics-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
