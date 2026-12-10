# aws-samples/sample-quicksuite-usage-dashboard

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-quicksuite-usage-dashboard](https://github.com/aws-samples/sample-quicksuite-usage-dashboard)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-quicksuite-usage-dashboard/blob/main/README.md)
- README blob SHA: 36091fbcf1a2b865c354772454c79653c547b449
- README bytes captured: 24033
- README truncated at capture limit: False
- Repository ID: 1139632396
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:48:23+00:00

### Short excerpt (up to 300 words)

> Deploys a complete analytics data "aws_ssoadmin_instances" "this" {} CloudWatch Vended Logs (CHAT, Terraform >= 1.9 AWS The S3 bucket policy

### README headings

- quicksuite-analytics
- What it does
- Dashboard
- Usage
- Requirements
- Configuration
- Dashboard sharing
- QuickSight service role
- KMS encryption (`s3_kms_key_arn`)
- Edit /tmp/kms-policy.json to add the statement above
- Cross-account IAM Identity Center (Control Tower)
- Pre-built Lambda layer
- Categorization configuration
- User tier configuration
- Cross-account CloudTrail setup
- Architecture
- Data pipeline
- Lambda functions
- S3 security
- Outputs
- Development
- Edit main.tf with your profile/region/admin group
- Run unit tests (69 tests)
- Validate Terraform
- Build Lambda layer (requires Docker)
- Full check (validate + test + lint)
- Trigger user sync manually
- Trigger SPICE refresh
- Project layout
- Terraform file naming

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Deploys a complete analytics

### Getting started and usage: Usage

> data "aws_ssoadmin_instances" "this" {}

### Architecture and design: Architecture

> CloudWatch Vended Logs (CHAT,

### Technology and requirements: Requirements

> Terraform >= 1.9 AWS

### Limitations and security: S3 security

> The S3 bucket policy

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 431,476 |
| Python | 142,488 |
| Makefile | 1,045 |
| Dockerfile | 192 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured)
- modules/quicksuite-analytics/lambda/dependencies_layer/Dockerfile (capture: captured)
- modules/quicksuite-analytics/lambda/dependencies_layer/requirements.txt (capture: captured) — dependency clues: boto3, pyarrow

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-11-19T04:20:16Z
- Last pushed: 2026-07-29T05:04:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-quicksuite-usage-dashboard)
- [README](https://github.com/aws-samples/sample-quicksuite-usage-dashboard/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-quicksuite-usage-dashboard/issues)
- [Releases](https://github.com/aws-samples/sample-quicksuite-usage-dashboard/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
