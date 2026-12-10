# aws-samples/sample-nextgen-agent-trainer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nextgen-agent-trainer](https://github.com/aws-samples/sample-nextgen-agent-trainer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nextgen-agent-trainer/blob/main/README.md)
- README blob SHA: 48facbd7d644b7db994f69632f6c700c2b9277da
- README bytes captured: 16558
- README truncated at capture limit: False
- Repository ID: 1275830277
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:19:49+00:00

### Short excerpt (up to 300 words)

> NextGen Agent Trainer (NAT) ┌─────────────────────────────────────────────────────────────┐ │ Data Layer AWS CLI configured with This is a sample

### README headings

- NextGen Agent Trainer
- Overview
- Problem Statement
- Solution Benefits
- Key Limitations
- Quick Start
- Prerequisites
- Deploy to AWS
- First-time setup
- 1. Upload data to S3 (creates the data bucket, validates scenarios, triggers KB ingestion)
- 2. Deploy infrastructure and application
- Scenario or KB content update only
- Code change only
- Cleanup
- Repository Structure
- Solution Architecture
- Configuration
- Environment Variables (auto-configured by deploy.sh)
- Scenario Management
- Data Structure
- Adding/Updating Scenarios
- Knowledge Base Content
- Adding a New Business Vertical
- Local Development
- Backend (needs a deployed AWS stack for Bedrock/DynamoDB/Cognito)
- Runs at: http://localhost:3000
- Frontend
- Runs at: http://localhost:5173
- Edit frontend/public/config.js to point cognitoUserPoolId/clientId at your deployed stack
- API Endpoints

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> NextGen Agent Trainer (NAT)

### Architecture and design: Solution Architecture

> ┌─────────────────────────────────────────────────────────────┐ │ Data Layer

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Key Limitations

> This is a sample

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 197,912 |
| CSS | 52,468 |
| Shell | 25,695 |
| HTML | 9,133 |
| JavaScript | 5,171 |
| Dockerfile | 2,354 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/Dockerfile (capture: captured)
- backend/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @smithy/node-http-handler, @smithy/types, @types/express, @types/node, amazon-cognito-identity-js, aws-jwt-verify, dotenv, express, express-rate-limit, fast-check, rxjs, socket.io, ts-node
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, socket.io-client, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-09-19T15:23:02Z
- Last pushed: 2026-11-12T02:46:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nextgen-agent-trainer)
- [README](https://github.com/aws-samples/sample-nextgen-agent-trainer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nextgen-agent-trainer/issues)
- [Releases](https://github.com/aws-samples/sample-nextgen-agent-trainer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
