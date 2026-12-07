# aws-samples/sample-agentcore-mcp-apps

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-mcp-apps](https://github.com/aws-samples/sample-agentcore-mcp-apps)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-mcp-apps/blob/main/README.md)
- README blob SHA: a21ed32102372b6e60bfff72ad5c15d9c6cd4dd2
- README bytes captured: 14042
- README truncated at capture limit: False
- Repository ID: 1296349983
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy an MCP server with MCP Apps (interactive HTML widgets) on Amazon Bedrock AgentCore Runtime, connected to AI hosts like ChatGPT and Claude — demonstrated with a Unicorn Rentals sample.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:20:46+00:00

### Short excerpt (up to 300 words)

> cd infrastructure/cdk npm install **How it works:** **MCP Server**: Node.js 22 This project implements multiple

### README headings

- AgentCore MCP Apps
- Tech Stack
- Demo
- Architecture
- How It Works
- Registration (Connecting the MCP App to an AI Host)
- Request Flow (Tool Calls)
- Resource Flow (Widget Rendering)
- Deployment
- Prerequisites
- Deploy in one command
- Verify your deployment
- Step 1: Build All Artifacts
- Step 2: Install CDK Dependencies
- Step 3: Bootstrap CDK (first time only)
- Step 4: Synthesize the CloudFormation Template
- Step 5: Deploy
- What gets deployed
- Connect to an MCP Host
- Security
- 1. WAF IP Allowlisting (AgentCore Gateway)
- 2. WAF Managed Rules (Common Attack Protection)
- 3. IAM Authentication (Gateway to Runtime)
- 4. Resource-Based Policy (AgentCore Runtime)
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 2: Install CDK Dependencies

> cd infrastructure/cdk npm install

### Architecture and design: Architecture

> **How it works:**

### Technology and requirements: Tech Stack

> **MCP Server**: Node.js 22

### Limitations and security: Security

> This project implements multiple

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 54,105 |
| Shell | 19,867 |
| Python | 13,780 |
| HCL | 13,262 |
| HTML | 4,569 |
| JavaScript | 2,336 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, typescript
- src/mcp-server/unicorn-rentals/package.json (capture: captured) — dependency clues: @aws-sdk/client-lambda, @modelcontextprotocol/ext-apps, @modelcontextprotocol/sdk, @types/cors, @types/express, @types/node, concurrently, cors, cross-env, esbuild, express, tsx, typescript, vite, vite-plugin-singlefile, zod

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 2
- Last updated: 2026-11-11T03:04:07Z
- Last pushed: 2026-10-18T14:13:36Z
- Topics: agentcore, amazon-bedrock, amazon-bedrock-agentcore, aws, aws-cdk, chatgpt, claude, mcp, mcp-apps, mcp-server, model-context-protocol, serverless, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-mcp-apps)
- [README](https://github.com/aws-samples/sample-agentcore-mcp-apps/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-mcp-apps/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-mcp-apps/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
