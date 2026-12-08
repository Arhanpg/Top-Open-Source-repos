# aws-samples/sample-amazon-connect-flow-promotion

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-connect-flow-promotion](https://github.com/aws-samples/sample-amazon-connect-flow-promotion)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-connect-flow-promotion/blob/main/README.md)
- README blob SHA: bab086ae7eb5bf192cd97bde0f09b628eb09a034
- README bytes captured: 23268
- README truncated at capture limit: False
- Repository ID: 1468656474
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:58:17+00:00

### Short excerpt (up to 300 words)

> To try the sample *Source, tooling and target An AWS account (or See SECURITY.md for the

### README headings

- Amazon Connect flow, module and view promotion
- Contents
- How to use this repository
- Choose a deployment model
- Architecture
- How it works
- Constraints and limitations
- Prerequisites
- Repository structure
- Deployment
- 1. Package the Lambdas
- 2. Source stack (source account)
- aws_region, name_prefix, source_env = "dev01", connect_instance_alias_suffix,
- enable_codecommit = true, create_cloudtrail = true if the account has no trail
- 3. Destination stack (each target account)
- aws_region, name_prefix, source_env = "dev01", target_env = "test01",
- create_import_bucket = true, pipeline_account_ids = ["<tooling account id>"]
- 4. Pipeline stack (tooling account)
- repository_name = <repo_name output>, environments = { test01 = { account_id, region } }
- Quick start: one account, no pipeline
- Using your own infrastructure
- Usage
- Testing
- Lambda unit tests (no AWS access needed)
- Terraform: validate and offline tests with a mocked provider (no credentials)
- Static analysis and dependency audit
- Cost
- Clean up
- Troubleshooting
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start: one account, no pipeline

> To try the sample

### Architecture and design: Architecture

> *Source, tooling and target

### Technology and requirements: Prerequisites

> An AWS account (or

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 794,042 |
| HCL | 137,418 |
| Shell | 1,942 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambdas/contact-flow-exporter/requirements.txt (capture: captured) — dependency clues: boto3, botocore, dulwich, urllib3
- lambdas/contact-flow-importer/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-30T17:24:17Z
- Last pushed: 2026-11-24T08:11:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-connect-flow-promotion)
- [README](https://github.com/aws-samples/sample-amazon-connect-flow-promotion/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-connect-flow-promotion/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-connect-flow-promotion/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
