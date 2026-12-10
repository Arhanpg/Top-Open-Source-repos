# aws-samples/sample-rds-agentic-well-architected-review

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rds-agentic-well-architected-review](https://github.com/aws-samples/sample-rds-agentic-well-architected-review)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rds-agentic-well-architected-review/blob/main/README.md)
- README blob SHA: f902d027584154cfebfdbac6ec1ca49be73cb6c8
- README bytes captured: 17832
- README truncated at capture limit: False
- Repository ID: 1240367194
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:56:23+00:00

### Short excerpt (up to 300 words)

> The RDS Agentic WAR **Multi-Agent Orchestration**: A Coordinator pip install -r requirements.txt pip install -r requirements.txt

### README headings

- Amazon RDS/Aurora Agentic Well-Architected Review
- Overview
- Use case details
- Use case Architecture
- Use case key Features
- Prerequisites
- Use case setup
- Clone the repository
- Create and activate a virtual environment
- Install dependencies
- Configure environment variables
- Edit .env and set:
- AWS_REGION=us-east-1
- AWS_PROFILE_LLM=your-aws-profile  (optional, uses default creds if empty)
- BEDROCK_MODEL_ID=anthropic.claude-sonnet-4-20250514-v1:0
- Step 1: Deploy MCP server Lambda functions (builds Docker images, pushes to Amazon ECR)
- Step 2: Create the AgentCore Gateway (Cognito + Gateway + target registration)
- Step 3: Update .env with the Gateway URL from setup output
- GATEWAY_URL=https://your-gateway-id.gateway.bedrock-agentcore.us-east-1.amazonaws.com/mcp
- Execution instructions
- Single Query Mode
- Full 5-pillar Well-Architected review
- Single pillar analysis
- Multiple pillars
- General question (no report generated)
- Filter by tags or attributes
- Via AgentCore CLI (with hot-reload)
- From project root
- Then invoke
- Development to Production Deployment Flow

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The RDS Agentic WAR

### Features and capabilities: Use case key Features

> **Multi-Agent Orchestration**: A Coordinator

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 82,433 |
| TypeScript | 9,947 |
| JavaScript | 3,391 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- app/agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, matplotlib, mcp, python-dotenv, run-mcp-servers-with-aws-lambda, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-10-06T13:04:16Z
- Last pushed: 2026-10-17T13:37:40Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rds-agentic-well-architected-review)
- [README](https://github.com/aws-samples/sample-rds-agentic-well-architected-review/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rds-agentic-well-architected-review/issues)
- [Releases](https://github.com/aws-samples/sample-rds-agentic-well-architected-review/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
