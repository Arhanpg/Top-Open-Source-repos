# aws-samples/sample-cloud-native-nanoclaw

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-cloud-native-nanoclaw](https://github.com/aws-samples/sample-cloud-native-nanoclaw)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-cloud-native-nanoclaw/blob/main/README.md)
- README blob SHA: b92c49dbb9f1b4cc56ece2b862af117b720f5ca7
- README bytes captured: 16429
- README truncated at capture limit: False
- Repository ID: 1200072863
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:46:49+00:00

### Short excerpt (up to 300 words)

> **English | 中文** User (Telegram/Discord/Slack) │ ▼ Node.js >= 20 Docker **Auth**: Cognito JWT on

### README headings

- Architecture
- Packages
- Key Decisions
- NanoClaw → Cloud Mapping
- Prerequisites
- Deployment
- One-Command Deploy
- Full deployment (default stage: dev)
- Deploy to a specific stage
- ECS Mode (China Regions)
- ECS mode deployment
- ECS mode uses:
- - Self-hosted OIDC auth service (replaces Cognito)
- - ECS Fargate dedicated task per session (replaces AgentCore microVMs)
- Each botId#groupJid gets its own Fargate task with warm pool for instant dispatch
- - Anthropic API (replaces Bedrock) — requires per-user API keys
- ECS Mode Parameters (CDK context)
- Teardown
- Local Development
- Run control plane locally (pointing at deployed AWS resources)
- Run web console locally
- Project Structure
- Message Flow
- Security
- Cost Estimate (single user)
- Documentation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> **English | 中文**

### Architecture and design: Architecture

> User (Telegram/Discord/Slack) │ ▼

### Technology and requirements: Prerequisites

> Node.js >= 20 Docker

### Limitations and security: Security

> **Auth**: Cognito JWT on

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,247,094 |
| Shell | 51,911 |
| Python | 39,394 |
| Go Template | 9,929 |
| Dockerfile | 9,607 |
| JavaScript | 1,236 |
| CSS | 637 |
| HTML | 580 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- agent-runtime/Dockerfile (capture: captured)
- agent-runtime/package.json (capture: captured) — dependency clues: @anthropic-ai/claude-agent-sdk, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-scheduler, @aws-sdk/client-secrets-manager, @aws-sdk/client-sqs, @aws-sdk/client-sts, @aws-sdk/lib-dynamodb, @aws/aws-distro-opentelemetry-node-autoinstrumentation, @clawbot/shared, @larksuiteoapi/node-sdk, @modelcontextprotocol/sdk, @opentelemetry/api, @opentelemetry/instrumentation, @types/node, cron-parser, docx, fastify, pino, tsx
- auth-service/Dockerfile (capture: captured)
- auth-service/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-secrets-manager, @aws-sdk/lib-dynamodb, @clawbot/shared, @fastify/rate-limit, @types/bcrypt, @types/node, bcrypt, fastify, jose, pino, tsx, typescript, ulid, vitest, zod
- control-plane/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 13
- Forks at capture: 3
- Last updated: 2026-10-07T10:47:43Z
- Last pushed: 2026-10-04T06:44:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-cloud-native-nanoclaw)
- [README](https://github.com/aws-samples/sample-cloud-native-nanoclaw/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-cloud-native-nanoclaw/issues)
- [Releases](https://github.com/aws-samples/sample-cloud-native-nanoclaw/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
