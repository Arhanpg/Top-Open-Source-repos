# aws-samples/sample-vonage-serverless-sonic

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-vonage-serverless-sonic](https://github.com/aws-samples/sample-vonage-serverless-sonic)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-vonage-serverless-sonic/blob/main/README.md)
- README blob SHA: 5b376acb27d9dc61cc75b3f603a1c4c0e438a34f
- README bytes captured: 5954
- README truncated at capture limit: False
- Repository ID: 1130737790
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:33:14+00:00

### Short excerpt (up to 300 words)

> This project demonstrates how The application uses a AWS Account with Bedrock

### README headings

- Serverless Telephony with Sonic and AgentCore Runtime
- Overview
- Architecture
- Prerequisites
- Project Structure
- Deployment
- 1. Prerequisites
- ### 2. Create a Vonage Application
- 2. Deploy Infrastructure
- 3. Configure Vonage
- How It Works
- 1. Incoming Call
- 2. Presigned URL Generation
- 3. WebSocket Connection
- 4. Audio Streaming
- 5. Response Processing
- Key Components
- Lambda Webhook Handler (`lambda/api/index.py`)
- AgentCore Runtime (`runtime/index.py`)
- NovaSonicBridge Class
- WebSocket Handler
- Configuration
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates how

### Architecture and design: Architecture

> The application uses a

### Technology and requirements: Prerequisites

> AWS Account with Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 18,288 |
| TypeScript | 4,603 |
| JavaScript | 2,063 |
| Dockerfile | 182 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, dotenv, jest, ts-jest, ts-node, typescript
- runtime/Dockerfile (capture: captured)
- runtime/requirements.txt (capture: captured) — dependency clues: aws_sdk_bedrock_runtime, fastapi, requests, smithy-aws-core, uvicorn, websockets
- lambda/api/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-07-16T14:27:29Z
- Last pushed: 2026-04-07T22:59:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-vonage-serverless-sonic)
- [README](https://github.com/aws-samples/sample-vonage-serverless-sonic/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-vonage-serverless-sonic/issues)
- [Releases](https://github.com/aws-samples/sample-vonage-serverless-sonic/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
