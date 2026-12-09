# aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account](https://github.com/aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account/blob/main/README.md)
- README blob SHA: 092f0c0f8d5c80537e574d3522668618ed820873
- README bytes captured: 18591
- README truncated at capture limit: False
- Repository ID: 1131113206
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:44:28+00:00

### Short excerpt (up to 300 words)

> 1. Clone the git The solution monitors Amazon One AWS account with See CONTRIBUTING for more

### README headings

- Monitor Amazon SageMaker Pipelines cross-account with custom Amazon CloudWatch dashboards
- Repository Structure
- Deployment
- Prerequisites
- Install dependencies
- Configuration of accounts and regions for deployment
- Notes
- Single-region deployment
- Validate synth of the stacks
- Deploy: the --all flag will deploy both stacks
- Example: Using a custom config file
- Multi-region deployment (same AWS account)
- Still using primary account credentials
- Repeat for other secondary regions in the same account
- Multi-account deployment
- Viewing the dashboard
- Troubleshooting
- Clean Up
- Solution overview
- Cross-account monitoring architecture
- Data flow
- Same-account and same-region flow
- Multi-account and multi-region flow
- Development
- Local Development
- Running tests using `nox`
- Using pre-commit
- Test IaC locally
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> 1. Clone the git

### Architecture and design: Cross-account monitoring architecture

> The solution monitors Amazon

### Technology and requirements: Prerequisites

> One AWS account with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 94,269 |
| Shell | 496 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-lambda-python-alpha, cdk-nag, constructs
- monitor_dashboard/lambda_details/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, pydantic
- monitor_dashboard/lambda_enrich/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, pydantic
- monitor_dashboard/lambda_record/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, pydantic
- monitor_dashboard/lambda_status/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-07-07T19:06:55Z
- Last pushed: 2026-07-28T06:29:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account)
- [README](https://github.com/aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account/issues)
- [Releases](https://github.com/aws-samples/sample-monitor-sagemaker-pipelines-cross-region-account/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
