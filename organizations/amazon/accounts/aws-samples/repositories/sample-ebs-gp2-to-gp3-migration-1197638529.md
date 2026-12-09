# aws-samples/sample-ebs-gp2-to-gp3-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ebs-gp2-to-gp3-migration](https://github.com/aws-samples/sample-ebs-gp2-to-gp3-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ebs-gp2-to-gp3-migration/blob/main/README.md)
- README blob SHA: 6db0b26d3707eb7521df58bee4553bb99a3ebe84
- README bytes captured: 15463
- README truncated at capture limit: False
- Repository ID: 1197638529
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:43:36+00:00

### Short excerpt (up to 300 words)

> aws s3 cp s3://ebs-logs-111122223333-us-east-2/ebs-migration-reports/LATEST/regional_summary.csv This solution uses Step AWS CLI configured with 6-hour cooldown between volume

### README headings

- Automate EBS gp2 to gp3 Migration at Scale with AWS Step Functions and AWS Lambda
- What This Does
- Migration Behavior
- Performance
- Resources Created
- Requirements
- Deploy
- Deployment Modes
- Upgrade from migration # EBS GP2 to GP3 Migration Solution
- Architecture
- Prerequisites
- Deployment
- Migration Process
- Deployment Examples
- Deploy migration workflow only
- Deploy with governance (Config monitoring)
- Deploy with SCP prevention
- Deploy complete solution
- Or simply use full mode
- Usage Commands
- Test Run (No Changes Made)
- Scan all regions
- Specific regions only
- Filter by tags
- Run Migration
- Migrate all GP2 volumes
- Migrate specific environment
- Check Status
- Check execution status
- List recent runs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: View summary

> aws s3 cp s3://ebs-logs-111122223333-us-east-2/ebs-migration-reports/LATEST/regional_summary.csv

### Architecture and design: Architecture

> This solution uses Step

### Technology and requirements: Requirements

> AWS CLI configured with

### Limitations and security: Limitations

> 6-hour cooldown between volume

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 202,331 |
| Shell | 21,322 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda-functions/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-05-28T17:00:54Z
- Last pushed: 2026-08-27T02:55:20Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ebs-gp2-to-gp3-migration)
- [README](https://github.com/aws-samples/sample-ebs-gp2-to-gp3-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ebs-gp2-to-gp3-migration/issues)
- [Releases](https://github.com/aws-samples/sample-ebs-gp2-to-gp3-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
