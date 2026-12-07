# aws-samples/sample-agentic-retail-dynamic-pricing-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-retail-dynamic-pricing-demo](https://github.com/aws-samples/sample-agentic-retail-dynamic-pricing-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-retail-dynamic-pricing-demo/blob/main/README.md)
- README blob SHA: cd207dbd89d1db50b886f7074ded2dd36bd031b2
- README bytes captured: 40041
- README truncated at capture limit: False
- Repository ID: 1296909385
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent AI system for autonomous retail pricing optimization using Amazon Bedrock AgentCore. 6 specialized agents orchestrate competitive intelligence, demand forecasting, and strategy synthesis to generate ranked pricing scenarios with human-in-the-loop governance.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:29:22+00:00

### Short excerpt (up to 300 words)

> **Orchestrates 6 AI agents git clone <REPOSITORY_URL> cd ┌─────────────────────────────────────────────────────────────────────┐ │ User Layer **Python 3.12+** **Node.js 20+** See CONTRIBUTING for more

### README headings

- Retail Dynamic Pricing Transformation - Agentic AI Solution [Demo]
- What It Does
- Architecture
- Key Design Decisions
- Project Structure
- Model Configuration
- During Initial Deployment
- Switching Models After Deployment
- Model Tiers
- Prerequisites
- Cost Disclaimer
- Setup & Deployment
- Quick Deploy (Recommended)
- Manual Deployment
- 1. Clone and Install
- Python environment
- Install the pinned/validated dependency set, then the project itself
- 2. Deploy Infrastructure (CDK)
- Bootstrap CDK (first time only)
- Deploy all stacks (DynamoDB, Cognito, API Gateway, Lambda, CloudFront, S3)
- 3. Create the IAM Role, AgentCore Gateway & Memory
- IAM role for AgentCore (re-run any time to update its permissions in place)
- Export MCP Server Lambda ARNs (get from: aws lambda list-functions --query "Functions[?starts_with(FunctionName,'rdp-mcp-')].[FunctionName,FunctionArn]" --output table)
- 4. Deploy AgentCore Agents
- Deploy all 6 agents to AgentCore Runtime
- 5. Re-deploy CDK (links agents to Lambda)
- 6. Seed Data
- 7. Create Cognito Demo Users
- 8. Build and Deploy Frontends
- Dashboard

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> **Orchestrates 6 AI agents

### Getting started and usage: 1. Clone and Install

> git clone <REPOSITORY_URL> cd

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ User Layer

### Technology and requirements: Prerequisites

> **Python 3.12+** **Node.js 20+**

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,313,314 |
| TypeScript | 422,471 |
| Shell | 39,287 |
| Dockerfile | 1,874 |
| JavaScript | 1,216 |
| HTML | 762 |
| CSS | 254 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, bedrock-agentcore, boto3, cdk-nag, constructs, hypothesis, moto, pydantic, pytest, pytest-cov, strands-agents
- requirements.txt (capture: captured) — dependency clues: PyJWT, PyYAML, annotated-types, anyio, attrs, aws-cdk-lib, aws-cdk.asset-awscli-v1, aws-cdk.asset-node-proxy-agent-v6, aws-cdk.cloud-assembly-schema, bedrock-agentcore, boto3, botocore, cattrs, cdk-nag, certifi, cffi, click, constructs, cryptography, docstring_parser
- frontend/dashboard/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, postcss, react, react-dom, react-router-dom, tailwindcss, typescript, vite
- frontend/storefront/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, axios, postcss, react, react-dom, react-router-dom, tailwindcss, typescript, vite
- backend/agents/agentcore/Dockerfile (capture: captured)
- backend/agents/agentcore/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, pydantic, strands-agents, urllib3, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 6
- Last updated: 2026-12-04T13:59:39Z
- Last pushed: 2026-11-16T18:42:01Z
- Topics: agentcore, amazon-bedrock, aws, aws-samples, cdk, dynamic-pricing, generative-ai, mcp, multi-agent, retail

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-retail-dynamic-pricing-demo)
- [README](https://github.com/aws-samples/sample-agentic-retail-dynamic-pricing-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-retail-dynamic-pricing-demo/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-retail-dynamic-pricing-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
