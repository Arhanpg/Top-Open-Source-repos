# aws-samples/sample-ephemeral-image-builder-orchestration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ephemeral-image-builder-orchestration](https://github.com/aws-samples/sample-ephemeral-image-builder-orchestration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ephemeral-image-builder-orchestration/blob/main/README.md)
- README blob SHA: d5e6b607753676153de26ee68b34202ce27b7096
- README bytes captured: 19479
- README truncated at capture limit: False
- Repository ID: 1481858787
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:28:01+00:00

### Short excerpt (up to 300 words)

> The API uses IAM The solution is made An AWS account, and See SECURITY.md for the

### README headings

- Ephemeral EC2 Image Builder Pipeline Orchestration
- Contents
- Architecture
- How it works
- Repository structure
- Prerequisites
- Deployment
- Step 1: Clone the repository
- Step 2: Configure AWS credentials
- Optional: Local development
- Step 3: Deploy the example Image Builder infrastructure
- Step 4: Build and deploy the orchestration stack
- Step 5: Get the API endpoint
- Usage
- Start a build
- Check build status
- Error responses
- Recipe and component format
- Recipe (JSON)
- Component (YAML)
- Monitoring and troubleshooting
- Clean up
- Costs
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> The API uses IAM

### Architecture and design: Architecture

> The solution is made

### Technology and requirements: Prerequisites

> An AWS account, and

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 51,599 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, tenacity
- src/api/lambdas/status/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3
- src/api/lambdas/trigger/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3
- src/state_machine/lambdas/cleanup_pipeline/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, tenacity
- src/state_machine/lambdas/create_pipeline/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, tenacity
- src/state_machine/lambdas/monitor_pipeline/requirements.txt (capture: captured) — dependency clues: aws-xray-sdk, boto3, tenacity

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-04T06:11:57Z
- Last pushed: 2026-12-03T09:21:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ephemeral-image-builder-orchestration)
- [README](https://github.com/aws-samples/sample-ephemeral-image-builder-orchestration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ephemeral-image-builder-orchestration/issues)
- [Releases](https://github.com/aws-samples/sample-ephemeral-image-builder-orchestration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
