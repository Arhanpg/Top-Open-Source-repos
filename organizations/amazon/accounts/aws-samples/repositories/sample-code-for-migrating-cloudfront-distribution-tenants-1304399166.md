# aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants](https://github.com/aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants/blob/main/README.md)
- README blob SHA: 051ffff65afb642eaf5bd672c000aa6128410723
- README bytes captured: 13590
- README truncated at capture limit: False
- Repository ID: 1304399166
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:07:36+00:00

### Short excerpt (up to 300 words)

> python migrate_cloudfront_tenants.py \ --source-distribution-id 1. Validates distribution ID Python 3.12+ boto3 installed Tenants with pending CloudFront-managed

### README headings

- CloudFront Multi-Tenant Distribution Migration
- Prerequisites
- Usage
- Arguments
- How It Works
- Output Separation
- Error Handling
- Concurrency
- Throttling
- Examples
- Dry run with table output (default)
- Dry run with CSV output piped to a file
- Verbose dry run to inspect tenant details
- Actual migration (continues on error)
- Actual migration (stops on first error)
- Non-interactive migration for CI/CD pipelines
- Non-interactive migration that also accepts config differences
- (required when configs differ and --yes is used)
- Required IAM Permissions
- Failure Logging
- Input Validation
- Known Limitations
- Idempotency
- Troubleshooting
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> python migrate_cloudfront_tenants.py \ --source-distribution-id

### Architecture and design: How It Works

> 1. Validates distribution ID

### Technology and requirements: Prerequisites

> Python 3.12+ boto3 installed

### Limitations and security: Known Limitations

> Tenants with pending CloudFront-managed

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 96,894 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, boto3-stubs, pytest, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-04T19:58:54Z
- Last pushed: 2026-07-17T22:41:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants)
- [README](https://github.com/aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-migrating-cloudfront-distribution-tenants/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
