# aws-samples/remote-swe-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/remote-swe-agents](https://github.com/aws-samples/remote-swe-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/remote-swe-agents/blob/main/README.md)
- README blob SHA: 86a40f51c6b8048b2ebc5e65a546bb7eebd56f19
- README bytes captured: 23988
- README truncated at capture limit: False
- Repository ID: 958382457
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Autonomous SWE agent working in the cloud!

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:55:05+00:00

### Short excerpt (up to 300 words)

> **Fully autonomous software development Some of the agent This system utilizes a Node.js (version 22 or AI agents provide powerful

### README headings

- Remote SWE Agents
- Key Features
- Examples
- Pull Requests Created by the Remote SWE Agents
- Installation Steps
- Prerequisites
- Quick Start
- 1. Clone the Repository
- 2. Environment Variables Setup
- Webapp User Creation (Recommended)
- Other Optional Settings
- 3. Deploy
- Optional: GitHub Integration
- Option A: Personal Access Token (PAT)
- Option B: GitHub App
- Re-deploy
- Optional: Slack Integration
- Create a Slack App
- Create SSM Parameters for Slack
- Update CDK Configuration
- (Optional) Restrict Access from Slack
- Re-deploy
- Accessing Your Deployed System
- GitHub Actions Integration
- Access Control (or Tenant Isolation Model)
- Useful Tips
- Prompting Best Practices
- Global Configuration via Web UI
- Integrating with MCP Servers
- How it works

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Fully autonomous software development

### Getting started and usage: Examples

> Some of the agent

### Architecture and design: How it works

> This system utilizes a

### Technology and requirements: Prerequisites

> Node.js (version 22 or

### Limitations and security: AI Agent Security Best Practices

> AI agents provide powerful

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 3,058,008 |
| JavaScript | 13,720 |
| CSS | 7,678 |
| Dockerfile | 5,460 |
| Shell | 2,339 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: patch-package, prettier, typescript, zod
- cdk/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm, @cdklabs/deploy-time-build, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-lambda, cdk-image-pipeline, cdk-nag, constructs, esbuild, jest, prettier, ts-jest, tsx, typescript
- packages/agent-core/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-eventbridge, @aws-sdk/client-lambda-microvms, @aws-sdk/client-s3, @aws-sdk/client-scheduler, @aws-sdk/client-ssm, @aws-sdk/client-sts, @aws-sdk/credential-providers, @aws-sdk/lib-dynamodb, @modelcontextprotocol/sdk, @octokit/rest, @slack/bolt, @types/js-yaml, @types/jsdom, @types/node, @types/web-push, @types/yauzl-promise
- packages/github-actions/package.json (capture: captured) — dependency clues: @actions/core, @actions/github, @octokit/rest, @remote-swe-agents/agent-core, @types/node, tsx, typescript
- packages/microvm-preview-proxy/Dockerfile (capture: captured)
- packages/microvm-preview-proxy/package.json (capture: captured) — dependency clues: @types/node, @types/ws, typescript, ws

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 243
- Forks at capture: 51
- Last updated: 2026-11-13T13:40:28Z
- Last pushed: 2026-10-06T01:50:38Z
- Topics: agentic-ai, bedrock, genai, mcp-client, vibe-coding

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/remote-swe-agents)
- [README](https://github.com/aws-samples/remote-swe-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/remote-swe-agents/issues)
- [Releases](https://github.com/aws-samples/remote-swe-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
