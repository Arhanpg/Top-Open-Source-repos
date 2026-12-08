# aws-samples/sample-aws-bedrock-twilio-voice-ai

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-bedrock-twilio-voice-ai](https://github.com/aws-samples/sample-aws-bedrock-twilio-voice-ai)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-bedrock-twilio-voice-ai/blob/main/README.md)
- README blob SHA: 0e892b16b6344900c5db459399116d978f68665f
- README bytes captured: 32552
- README truncated at capture limit: False
- Repository ID: 1170946589
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:25:12+00:00

### Short excerpt (up to 300 words)

> **Secure Configuration**: All secrets The agent uses Amazon **Domain Setup (Required):** 1. **This is a Proof

### README headings

- AWS Bedrock Twilio Voice AI
- Architecture
- Key Capabilities
- ⚠️ Security & Production Readiness
- Critical Security Considerations
- Input Validation & PII Protection
- Quick Start
- Prerequisites
- 1. Deploy Infrastructure
- 2. Update Contact Information
- Update phone number (used for SMS and calls)
- Update email address (used for emails)
- Update display name (optional)
- 3. Setup Amplify Frontend (Manual)
- Knowledge Base Setup (Optional but Recommended)
- Manual Knowledge Base Creation:
- Alternative: Skip Knowledge Base
- Update Configuration with Knowledge Base ID
- 1. Update Parameter Store:
- If you created a Knowledge Base:
- If you skipped Knowledge Base:
- 2. Upload Documents (if using Knowledge Base):
- Default DynamoDB Records
- Sample Use Case Record:
- Architecture
- Scaling and Resilience Configuration
- Subdomains
- 1. `webrtc.your-domain.com` (Amplify - React Client)
- 2. `api.webrtc.your-domain.com` (ALB - Node.js Server)
- 3. `parse.your-domain.com` (MX Record - Email Routing)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Secure Configuration**: All secrets

### Architecture and design: Architecture

> The agent uses Amazon

### Technology and requirements: Prerequisites

> **Domain Setup (Required):** 1.

### Limitations and security: ⚠️ Security & Production Readiness

> **This is a Proof

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 419,008 |
| TypeScript | 28,296 |
| CSS | 7,038 |
| HTML | 240 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- client/package.json (capture: captured) — dependency clues: @twilio-paste/core, @twilio-paste/icons, @twilio/voice-sdk, axios, jotai, nanoid, react, react-audio-visualize, react-audio-voice-recorder, react-dom, react-international-phone, react-router-dom, react-scripts, react-use-websocket, uuid
- infrastructure/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- server/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb, @langchain/aws, @langchain/core, @sendgrid/inbound-mail-parser, @sendgrid/mail, axios, cors, dotenv, express, file-system-db, langchain, multer, node-fetch, twilio, ws, zod

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 6
- Last updated: 2026-04-25T05:41:45Z
- Last pushed: 2026-03-16T13:43:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-bedrock-twilio-voice-ai)
- [README](https://github.com/aws-samples/sample-aws-bedrock-twilio-voice-ai/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-bedrock-twilio-voice-ai/issues)
- [Releases](https://github.com/aws-samples/sample-aws-bedrock-twilio-voice-ai/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
