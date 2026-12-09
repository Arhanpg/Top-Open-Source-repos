# aws-samples/sample-cloudfront-access-logs-queries-v2

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloudfront-access-logs-queries-v2](https://github.com/aws-samples/sample-cloudfront-access-logs-queries-v2)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloudfront-access-logs-queries-v2/blob/main/README.md)
- README blob SHA: d6e728d8e8ce83fecac6d89f633901ae682324b0
- README bytes captured: 21514
- README truncated at capture limit: False
- Repository ID: 1184507392
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project modernizes the original amazon-cloudfront-access-logs-queries sample by leveraging Amazon CloudFront's V2 Standard logging to deliver logs directly to Amazon S3 in a query-optimized format.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:49:12+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements-dev.txt See ARCHITECTURE.md for detailed Python 3.13 or later This project includes automated

### README headings

- CloudFront Access Logs Queries V2
- Architecture
- Key Improvements
- Prerequisites
- Supported AWS Regions
- Configuration Parameters
- Project Setup
- Deployment
- Required IAM Permissions
- CloudFront Configuration
- Single Distribution Setup
- Multiple Distributions Setup
- Step 1: Initial Single Distribution Deployment
- Initial deployment creates S3 bucket and infrastructure
- Step 2: Add Additional Distributions
- Add additional distributions via parameters
- Step 3: Configure Each Distribution
- Partition Structure
- Querying Logs
- Using the Formatted View (Recommended)
- Time-Based Queries Across All Distributions
- Specific Distribution Queries
- Subset of Distributions
- Advanced Analytics Queries
- Partition Pruning for Performance
- Best Practices
- Partition Column Reference
- Performance Tips
- Development
- Testing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install test dependencies

> pip install -r requirements-dev.txt

### Architecture and design: Architecture

> See ARCHITECTURE.md for detailed

### Technology and requirements: Prerequisites

> Python 3.13 or later

### Limitations and security: Security Scanning

> This project includes automated

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 95,576 |
| Batchfile | 437 |
| HTML | 212 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-xray-sdk, aws_lambda_powertools, boto3, botocore, cdk-nag, constructs, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-03-31T06:43:52Z
- Last pushed: 2026-04-14T00:26:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloudfront-access-logs-queries-v2)
- [README](https://github.com/aws-samples/sample-cloudfront-access-logs-queries-v2/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloudfront-access-logs-queries-v2/issues)
- [Releases](https://github.com/aws-samples/sample-cloudfront-access-logs-queries-v2/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
