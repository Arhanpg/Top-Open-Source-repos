# aws-samples/sample-ukg-for-mfg

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ukg-for-mfg](https://github.com/aws-samples/sample-ukg-for-mfg)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ukg-for-mfg/blob/main/README.md)
- README blob SHA: 296fc66003ef1c1c9e94485db2991b4fb05361e9
- README bytes captured: 21637
- README truncated at capture limit: False
- Repository ID: 1218985748
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An Agentic AI approach to connecting manufacturing data across ERP, MES, CMMS, PLM, and IoT systems using a dynamic system registry and natural language interface. Built with Amazon Bedrock AgentCore, Strands Agents SDK, and FastAPI.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:14:12+00:00

### Short excerpt (up to 300 words)

> **Data Discovery & Registration** 1. **Clone the repository**: The application uses two Install CDK CLI globally: See CONTRIBUTING for more

### README headings

- Sample Unified Knowledge Graph for Manufacturing
- Table of Contents
- Why This Project?
- Key Features
- Prerequisites
- AWS Requirements
- Quick Start
- Deployment Options
- Deployment Command
- Examples
- Deploy with CloudFront + Lambda Web Adapter (default, cheapest)
- Deploy with ECS Express Gateway (always-on, no cold starts)
- Deploy both simultaneously
- Dry run — see what would be deployed
- Cost Breakdown
- Architecture
- Strands Agents
- Key Components
- Stacks
- Multi-Region Deployment
- Deploy to us-east-1
- Deploy to eu-west-1 (same account)
- Local Development
- Sync .env from AWS Secrets Manager (auto-populates all values)
- Or with DEV_MODE (bypasses Cognito authentication)
- Run locally
- Useful Commands
- List all CDK stacks
- Deploy a specific stack
- View stack differences before deploying

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Data Discovery & Registration**

### Getting started and usage: Quick Start

> 1. **Clone the repository**:

### Architecture and design: Architecture

> The application uses two

### Technology and requirements: Prerequisites

> Install CDK CLI globally:

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 942,960 |
| HTML | 672,728 |
| TypeScript | 287,033 |
| JavaScript | 200,151 |
| Shell | 88,835 |
| Dockerfile | 3,302 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-discovery/Dockerfile (capture: captured)
- agent-discovery/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, beautifulsoup4, bedrock-agentcore, boto3, httpx, lxml, mcp, mcp-proxy-for-aws, pyyaml, strands-agents, strands-agents-tools
- agent-explorer/Dockerfile (capture: captured)
- agent-explorer/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, beautifulsoup4, bedrock-agentcore, boto3, httpx, lxml, mcp, mcp-proxy-for-aws, strands-agents, strands-agents-tools
- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, fast-check, jest, source-map-support, ts-jest, ts-node, typescript
- chatapp/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2026-11-12T04:55:28Z
- Last pushed: 2026-12-01T02:15:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ukg-for-mfg)
- [README](https://github.com/aws-samples/sample-ukg-for-mfg/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ukg-for-mfg/issues)
- [Releases](https://github.com/aws-samples/sample-ukg-for-mfg/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
