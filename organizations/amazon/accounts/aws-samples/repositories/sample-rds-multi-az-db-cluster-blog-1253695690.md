# aws-samples/sample-rds-multi-az-db-cluster-blog

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-multi-az-db-cluster-blog](https://github.com/aws-samples/sample-rds-multi-az-db-cluster-blog)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-multi-az-db-cluster-blog/blob/main/README.md)
- README blob SHA: ff07d5702b5c0df3e43f6d83451bc595228a29ee
- README bytes captured: 11499
- README truncated at capture limit: False
- Repository ID: 1253695690
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:01:11+00:00

### Short excerpt (up to 300 words)

> The unified CloudFormation template

### README headings

- RDS Multi-AZ DB Cluster — Cross-Account Refresh Automation
- Project Goal
- Architecture
- The 6-Step Workflow
- Source Account (PRD) — Source Lambda
- Destination Account (DEV/UAT) — Destination Lambda
- Key Constraints & Gotchas
- Aurora PostgreSQL Alternative
- Project Structure
- Prerequisites
- Account A (Source / Production)
- Account B (Destination / Dev/UAT)
- Deployment
- Step 1: Grant cross-account KMS access (Account A)
- Step 2: Deploy destination prereqs (Account B)
- Step 3: Package and deploy — source mode (Account A)
- Package (zips src/ and uploads to S3 automatically)
- Deploy
- Step 4: Package and deploy — destination mode (Account B)
- Package (uses Account B's S3 bucket)
- Deploy
- Running the Pipeline
- CLI
- Console
- How It Works
- References

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> The unified CloudFormation template

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 83,479 |
| Shell | 3,103 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, moto, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-10-06T13:04:19Z
- Last pushed: 2026-06-01T19:41:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-multi-az-db-cluster-blog)
- [README](https://github.com/aws-samples/sample-rds-multi-az-db-cluster-blog/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-multi-az-db-cluster-blog/issues)
- [Releases](https://github.com/aws-samples/sample-rds-multi-az-db-cluster-blog/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
