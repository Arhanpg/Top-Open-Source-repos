# aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore](https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 639e639c18cd14689d45a6701e62b4632d3618c7
- README bytes captured: 65320
- README truncated at capture limit: False
- Repository ID: 1162268824
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:31:40+00:00

### Short excerpt (up to 300 words)

> Per-user Firecracker microVM isolation uv venv .venv uv The diagram shows the **AWS Account** with Bedrock This solution applies **defense-in-depth**

### README headings

- OpenClaw on AWS Bedrock AgentCore
- Table of Contents
- Features
- Architecture
- How it works
- Choosing a branch (V2 or V1)
- Prerequisites
- Quick Start
- 1. Clone and configure
- Set your AWS account and region
- 2. Install dependencies
- 3. Bootstrap CDK (first time only)
- 4. Install the deployment SDK
- 5. Deploy
- Build modes
- Build on CodeBuild (no local Docker)
- Once: deploy the build stack (same ECR_REPOSITORY as deploy.sh, if you override it)
- Each image: zip bridge/, upload it, build and push v<image_version> from cdk.json
- Deploy that image (first deploy), or release it as a new endpoint
- Running individual phases
- 6. Store your Telegram bot token
- 7. Set up Telegram webhook and add yourself to the allowlist
- Get Router API URL
- Get the webhook secret (used for request validation)
- Point Telegram to the webhook with secret_token for validation
- Add yourself to the allowlist (find your ID via @userinfobot on Telegram)
- 8. Verify
- Configuration
- Per-user model switching
- Per-user daily cost limit

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Per-user Firecracker microVM isolation

### Getting started and usage: 2. Install dependencies

> uv venv .venv uv

### Architecture and design: Architecture

> The diagram shows the

### Technology and requirements: Prerequisites

> **AWS Account** with Bedrock

### Limitations and security: Security

> This solution applies **defense-in-depth**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,268,323 |
| JavaScript | 1,911,433 |
| Shell | 80,456 |
| Dockerfile | 20,007 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- bridge/Dockerfile (capture: captured)
- bridge/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-scheduler, @aws-sdk/client-secrets-manager, @aws-sdk/client-sts, @aws-sdk/credential-provider-node, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @smithy/signature-v4, clawpdf, playwright-core, ws
- redteam/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, promptfoo
- bridge/skills/eventbridge-cron/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-scheduler, @aws-sdk/lib-dynamodb
- bridge/skills/s3-user-files/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/s3-request-presigner, clawpdf

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 177
- Forks at capture: 57
- Last updated: 2026-12-05T00:12:28Z
- Last pushed: 2026-11-25T00:36:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-host-openclaw-on-amazon-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
