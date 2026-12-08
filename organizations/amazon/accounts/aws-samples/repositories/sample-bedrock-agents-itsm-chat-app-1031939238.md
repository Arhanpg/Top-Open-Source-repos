# aws-samples/sample-bedrock-agents-itsm-chat-app

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agents-itsm-chat-app](https://github.com/aws-samples/sample-bedrock-agents-itsm-chat-app)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agents-itsm-chat-app/blob/main/README.md)
- README blob SHA: 5026da6655bb8aa0b2a7e7dbd3dc97a3eaad7f52
- README bytes captured: 17650
- README truncated at capture limit: False
- Repository ID: 1031939238
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:36:00+00:00

### Short excerpt (up to 300 words)

> This application supports two Before deploying the application, As a best practice,

### README headings

- Bedrock ITSM Chat Application
- Implementation Options
- 1. Bedrock Agents (Prototype-Focused) - `src/bedrock-agents-itsm/`
- 2. Bedrock AgentCore (Production-Ready) - `src/bedrock-agentcore-itsm/`
- Choosing Your Implementation
- Decision Matrix
- When to Choose Bedrock Agents
- When to Choose Bedrock AgentCore
- Migration Between Implementations
- Prerequisites
- Deployment Instructions
- Option 1: Bedrock Agents Implementation (Recommended for prototypes)
- Option 2: Bedrock AgentCore Implementation (Recommended for production)
- Chat Application Deployment
- Security Configuration (Optional)
- Architecture
- Shared Components
- Bedrock Agents Architecture (Prototype-Focused)
- Bedrock AgentCore Architecture (Production-Ready)
- Chat Application Architecture (Shared)
- Accessing the Chat Application
- Fetch, tail, and filter Lambda function logs
- Cleanup
- For Bedrock Agents Implementation
- For Bedrock AgentCore Implementation
- Delete the main stacks
- Clean up ECR repository (optional)
- Clean up local Docker images (optional)
- For Both Implementations (if you deployed both)
- Delete chat application (shared)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> This application supports two

### Technology and requirements: Prerequisites

> Before deploying the application,

### Limitations and security: Security Configuration (Optional)

> As a best practice,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 17,262 |
| JavaScript | 15,190 |
| CSS | 2,714 |
| HTML | 1,104 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/bedrock-agentcore-itsm/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, pydantic, python-dotenv, requests, strands-agents, urllib3, uvicorn
- src/bedrock-agentcore-itsm/functions/create-itsm/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb
- src/bedrock-agentcore-itsm/functions/lookup-itsm/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb
- src/chat-app/functions/chat-function/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-agentcore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-01-23T16:25:09Z
- Last pushed: 2026-01-23T16:24:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agents-itsm-chat-app)
- [README](https://github.com/aws-samples/sample-bedrock-agents-itsm-chat-app/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agents-itsm-chat-app/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agents-itsm-chat-app/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
