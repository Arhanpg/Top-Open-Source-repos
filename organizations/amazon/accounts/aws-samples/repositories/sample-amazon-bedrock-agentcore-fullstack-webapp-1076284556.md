# aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp/blob/main/README.md)
- README blob SHA: 4592799e0a976c1a1b7971d851c59c75bcba7c8a
- README bytes captured: 28870
- README truncated at capture limit: False
- Repository ID: 1076284556
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Starter template for deploying AI agents with Amazon Bedrock AgentCore. Complete infrastructure scaffolding with authentication, API, and web interface - all automated in one command.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:35:04+00:00

### Short excerpt (up to 300 words)

> **Chat Components**: ChatBubble, Avatar, **1. Change Support Prompts** Flow: 1. Browser loads **AWS CLI v2.31.13 or **Authentication required** - API

### README headings

- Amazon Bedrock AgentCore - Automated Full-Stack Deployment
- Architecture
- Quick Start
- Cloud Deployment
- Prerequisites
- ⚠️ Important: Region Requirements
- One-Command Deploy
- Test Your App
- Local Development Mode
- Stack Architecture
- Project Structure
- How It Works
- Deployment Flow
- Request Flow
- Key Components
- 1. Authentication (`AgentCoreAuth` stack)
- 2. Agent (`agent/strands_agent.py`)
- 3. Container Build
- 4. Lambda Waiter (Critical Component)
- 5. Direct AgentCore Integration
- 6. IAM Permissions
- 7. Built-in Observability
- Manual Deployment
- 1. Bootstrap CDK (one-time setup)
- 2. Deploy Infrastructure
- 3. Deploy Authentication
- 4. Deploy Runtime (triggers build automatically)
- 5. Deploy Frontend
- Updating the Agent
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key UI Features in This Demo

> **Chat Components**: ChatBubble, Avatar,

### Getting started and usage: Quick Customization Examples

> **1. Change Support Prompts**

### Architecture and design: Architecture

> Flow: 1. Browser loads

### Technology and requirements: Prerequisites

> **AWS CLI v2.31.13 or

### Limitations and security: Security

> **Authentication required** - API

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 60,620 |
| PowerShell | 24,227 |
| Shell | 15,788 |
| JavaScript | 11,321 |
| CSS | 3,292 |
| Python | 2,482 |
| Dockerfile | 1,008 |
| HTML | 301 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, strands-agents, strands-agents-tools, uv
- cdk/package.json (capture: captured) — dependency clues: @cloudscape-design/chat-components, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, typescript
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/chat-components, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, amazon-cognito-identity-js, react, react-dom, react-markdown, remark-gfm, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 77
- Forks at capture: 14
- Last updated: 2026-10-26T22:03:11Z
- Last pushed: 2026-06-30T11:11:45Z
- Topics: agentcore, agentic-ai, amazon, aws, bedrock, cdk, cloudscape-design, cognito, genai, starter-kit

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp)
- [README](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-fullstack-webapp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
