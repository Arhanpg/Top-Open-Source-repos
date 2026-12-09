# aws-samples/sample-governed-finops-agent-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-governed-finops-agent-bedrock-agentcore](https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 4d641455a820ae2fd1213f040515ef10e479d7f8
- README bytes captured: 6827
- README truncated at capture limit: False
- Repository ID: 1288732557
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:07:16+00:00

### Short excerpt (up to 300 words)

> **Conversational Cost Analysis** — git clone https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore.git cd The system uses five AWS Account with Administrator See CONTRIBUTING for more

### README headings

- AgentCore Cost Optimizer
- Features
- Architecture
- Prerequisites
- Quick Start
- 1. Clone and Install
- 2. Deploy Backend
- Bootstrap CDK (first time only)
- Deploy all stacks (~15-20 minutes)
- 3. Deploy Frontend
- Fill .env with CDK outputs (UserPoolId, ClientId, IdentityPoolId, RuntimeArn, etc.)
- Post-Deployment Setup
- 1. Create a User
- 2. Assign User to a Cognito Group (Required)
- 3. Subscribe Approvers to SNS (Required for HITL)
- Usage
- Project Structure
- Deployment Stacks
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Conversational Cost Analysis** —

### Getting started and usage: 1. Clone and Install

> git clone https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore.git cd

### Architecture and design: Architecture

> The system uses five

### Technology and requirements: Prerequisites

> AWS Account with Administrator

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 172,940 |
| Python | 137,787 |
| CSS | 21,222 |
| Shell | 20,547 |
| JavaScript | 8,988 |
| Dockerfile | 2,229 |
| HTML | 405 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, boto3-stubs, httpx, mcp, mypy, opentelemetry-instrumentation, pytest, pytest-asyncio, pytest-cov, ruff, strands-agents
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @eslint/js, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, cdk-nag, constructs, eslint, jest, ts-jest, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/auth, @aws-amplify/ui-react, @aws-crypto/sha256-js, @aws-sdk/protocol-http, @aws-sdk/signature-v4, @eslint/js, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, aws-amplify, eslint, eslint-plugin-react, eslint-plugin-react-hooks, react, react-dom, react-markdown, react-router-dom, recharts
- lambda/approval/requirements.txt (capture: captured) — dependency clues: boto3
- lambda/remediation/requirements.txt (capture: captured) — dependency clues: boto3
- lambda/risk_interceptor/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-03T00:05:04Z
- Last pushed: 2026-09-13T21:32:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-governed-finops-agent-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
