# aws-samples/sample-strands-world-id

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-strands-world-id](https://github.com/aws-samples/sample-strands-world-id)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-strands-world-id/blob/main/README.md)
- README blob SHA: 8948918f3d1f6d059adc82a76f648322b437bcfc
- README bytes captured: 27007
- README truncated at capture limit: False
- Repository ID: 1192183941
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:36:35+00:00

### Short excerpt (up to 300 words)

> cd cdk && npm ┌──────────────────┐ │ Browser │ **AWS CLI** configured with

### README headings

- AnyCompany Agent
- Architecture
- Components
- Sequence Diagrams
- Chat Message Flow
- Checkout with World ID v4 Verification
- Prerequisites
- World ID Setup
- 1. Create a World ID App
- 2. Configure an Action
- 3. Update Configuration
- How It Works
- Quick Start
- 1. Install CDK dependencies
- 2. Store your World ID RP signing key in SSM (one-time setup)
- 3. Deploy (builds frontend, generates config, deploys everything)
- 4. Seed the product catalog
- Project Structure
- Configuration
- Frontend Config (`frontend/public/config.js`)
- Environment Variables
- DynamoDB Schema
- Agent Tools
- Testing
- Local Development
- End-to-End Test via CLI
- Create a session
- Send a chat message
- Security
- Session Management

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install CDK dependencies

> cd cdk && npm

### Architecture and design: Architecture

> ┌──────────────────┐ │ Browser │

### Technology and requirements: Prerequisites

> **AWS CLI** configured with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 49,671 |
| JavaScript | 48,887 |
| TypeScript | 19,303 |
| CSS | 10,532 |
| Dockerfile | 1,715 |
| HTML | 668 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, coincurve, httpx, pycryptodome, strands-agents, strands-agents-tools
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, @worldcoin/idkit, react, react-dom, vite
- scripts/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-03-26T02:15:22Z
- Last pushed: 2026-06-17T15:37:09Z
- Topics: agentcore, amazon-bedrock, aws, cdk, generative-ai, proof-of-human, python, react, strands-agents, world-id

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-strands-world-id)
- [README](https://github.com/aws-samples/sample-strands-world-id/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-strands-world-id/issues)
- [Releases](https://github.com/aws-samples/sample-strands-world-id/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
