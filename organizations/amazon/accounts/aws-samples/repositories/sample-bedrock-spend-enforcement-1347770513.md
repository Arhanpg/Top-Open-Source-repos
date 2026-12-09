# aws-samples/sample-bedrock-spend-enforcement

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-spend-enforcement](https://github.com/aws-samples/sample-bedrock-spend-enforcement)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-spend-enforcement/blob/main/README.md)
- README blob SHA: ba9d020e788ec93f24f080fcf323c21a15b44fec
- README bytes captured: 28081
- README truncated at capture limit: False
- Repository ID: 1347770513
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:54:24+00:00

### Short excerpt (up to 300 words)

> Once deployed, the enforcement The system follows a Before deploying, you need:

### README headings

- Bedrock Spend Enforcement
- Architecture
- Prerequisites
- Lambda packaging
- Deploying
- 1. `infra/dynamodb.yaml` — state and exceptions tables
- 2. `infra/lambda.yaml` — enforcement Lambda, EventBridge trigger, Athena-results bucket
- 3. `infra/athena.yaml` — Glue table and cost view
- 4. `infra/slash-command.yaml` — Slack slash commands and interactivity
- Usage
- Tiered thresholds
- Slack slash commands and notifications
- Required IAM permissions
- Troubleshooting
- Cleanup
- Differences from production
- Going further: separate Bedrock/Identity Center account
- Customization reference
- Getting help
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> Once deployed, the enforcement

### Architecture and design: Architecture

> The system follows a

### Technology and requirements: Prerequisites

> Before deploying, you need:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 197,051 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda/requirements.txt (capture: captured) — dependency clues: boto3, cfn-lint, pytest, pytest-cov, slack-sdk

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2026-10-29T18:03:44Z
- Last pushed: 2026-08-28T21:42:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-spend-enforcement)
- [README](https://github.com/aws-samples/sample-bedrock-spend-enforcement/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-spend-enforcement/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-spend-enforcement/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
