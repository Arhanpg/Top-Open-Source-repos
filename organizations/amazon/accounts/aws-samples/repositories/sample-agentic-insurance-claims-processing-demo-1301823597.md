# aws-samples/sample-agentic-insurance-claims-processing-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-insurance-claims-processing-demo](https://github.com/aws-samples/sample-agentic-insurance-claims-processing-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-insurance-claims-processing-demo/blob/main/README.md)
- README blob SHA: b30e1acbb4f633160f7be6a8b37af5b2c914bb8c
- README bytes captured: 30609
- README truncated at capture limit: False
- Repository ID: 1301823597
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample multi-agent AI system for life insurance claims processing using Amazon Bedrock AgentCore. Six specialist agents orchestrate identity verification, document extraction, policy validation, fraud detection, and adjudication with human-in-the-loop governance.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:19:46+00:00

### Short excerpt (up to 300 words)

> **Orchestrates 6 AI agents** ┌──────────────────────────────────────────────────────────────────┐ │ Frontend (React AWS Account with Bedrock This repository enforces Multi-Factor

### README headings

- Insurance Claims Processing — Agentic AI Solution
- What It Does
- Architecture
- How Claim Processing Works
- User Portals
- Claimant Portal (`claimant1` / `Test123!Pass`)
- Adjuster Workbench (`adjuster1` / `Test123!Pass`)
- Business Dashboard (`business1` / `Test123!Pass`)
- Test Scenarios
- Quick Start
- Important Notice
- Prerequisites
- Deploy
- Full deployment (7 phases)
- Or manually:
- 1. Select AI model (scans available models, flags legacy, recommends best)
- 2. Deploy infrastructure (3 CDK stacks)
- 3. Create OpenSearch indices (run in parallel during deploy)
- 4. Load knowledge base data
- 5. Create Cognito users (claimant1, adjuster1, business1)
- 6. Build and deploy frontend
- Create .env with API_URL, USER_POOL_ID, USER_POOL_CLIENT_ID from outputs.json
- Model Configuration
- During Initial Deployment
- Switching Models After Deployment
- Model Tiers
- Technology Stack
- Backend
- Frontend
- AI/ML

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> **Orchestrates 6 AI agents**

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────────────┐ │ Frontend (React

### Technology and requirements: Prerequisites

> AWS Account with Bedrock

### Limitations and security: Security Note

> This repository enforces Multi-Factor

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 225,573 |
| Python | 202,257 |
| Shell | 26,600 |
| CSS | 2,964 |
| Dockerfile | 2,610 |
| JavaScript | 581 |
| HTML | 400 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @tanstack/react-query, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, amazon-cognito-identity-js, autoprefixer, aws-amplify, axios, date-fns, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, lucide-react, postcss, qrcode.react, react, react-dom, react-router-dom
- backend/agents/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, strands-agents
- backend/infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, typescript
- backend/knowledge-bases/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pyyaml
- backend/agents/adjudication/Dockerfile (capture: captured)
- backend/agents/adjudication/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 5
- Last updated: 2026-12-05T09:27:35Z
- Last pushed: 2026-12-05T05:35:24Z
- Topics: agentcore, amazon-bedrock, aws, aws-samples, cdk, claims-processing, eventbridge, generative-ai, insurance, multi-agent

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-insurance-claims-processing-demo)
- [README](https://github.com/aws-samples/sample-agentic-insurance-claims-processing-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-insurance-claims-processing-demo/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-insurance-claims-processing-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
