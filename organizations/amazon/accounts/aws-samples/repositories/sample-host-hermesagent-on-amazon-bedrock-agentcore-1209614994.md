# aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore](https://github.com/aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 0813da07db5f26729bbf356fa3470241ae081c9c
- README bytes captured: 12582
- README truncated at capture limit: False
- Repository ID: 1209614994
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:30:51+00:00

### Short excerpt (up to 300 words)

> **Per-user isolation** — Firecracker npm install Telegram / Slack / **AWS Account** with Bedrock ./scripts/deploy.sh phase1

### README headings

- Hermes Agent on Amazon Bedrock AgentCore
- Architecture
- Key Features
- How It Works
- Project Structure
- Prerequisites
- Deployment
- Quick Start
- Clone
- Setup Python environment
- Install CDK
- Deploy all three phases
- Phase-by-Phase
- Phase 1: Foundation (VPC, security, guardrails, IAM)
- Phase 2: Build & deploy Hermes Agent container to AgentCore
- Phase 3: Router Lambda, cron, monitoring
- Phase 4 (optional): ECS Gateway for WeChat + Feishu long-lived connections
- Phase 4: ECS Gateway (Optional)
- WeChat
- Feishu
- Invocation
- AgentCore CLI
- Single message
- Multi-turn conversation
- Python SDK (boto3)
- Channel Integration
- Discord
- Telegram / Slack
- WeChat (Phase 4 — ECS Gateway)
- Step 1: Obtain WeChat Token

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Per-user isolation** — Firecracker

### Getting started and usage: Install CDK

> npm install

### Architecture and design: Architecture

> Telegram / Slack /

### Technology and requirements: Prerequisites

> **AWS Account** with Bedrock

### Limitations and security: Phase 1: Foundation (VPC, security, guardrails, IAM)

> ./scripts/deploy.sh phase1

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 176,163 |
| Shell | 43,018 |
| Dockerfile | 6,630 |
| JavaScript | 3,391 |
| TypeScript | 2,645 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: aws-cdk
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, botocore, constructs, litellm
- bridge/Dockerfile (capture: captured)
- gateway/Dockerfile (capture: captured)
- agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- app/hermes/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 47
- Forks at capture: 11
- Last updated: 2026-11-26T05:26:57Z
- Last pushed: 2026-07-24T03:01:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-host-hermesagent-on-amazon-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
