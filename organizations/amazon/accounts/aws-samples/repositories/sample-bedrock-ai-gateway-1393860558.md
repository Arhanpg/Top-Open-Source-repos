# aws-samples/sample-bedrock-ai-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-ai-gateway](https://github.com/aws-samples/sample-bedrock-ai-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-ai-gateway/blob/main/README.md)
- README blob SHA: 1d80bba68925cab7951f6fc71c5d8d8eb87a9aa3
- README bytes captured: 39696
- README truncated at capture limit: False
- Repository ID: 1393860558
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample code provides a method to manage AI costs i.e Tokenomics and provides method to protect and rate limit consumers

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:36:24+00:00

### Short excerpt (up to 300 words)

> Deployment is split into pip3 install 'boto3>=1.43' 'bedrock-agentcore[strands-agents]>=1.0.3' pip3 install opensearch-py requests-aws4auth The gateway supports two Several security controls are

### README headings

- Token Sovereignty: Sample AI Gateway for Enterprise Amazon Bedrock Governance
- Architecture
- Prerequisites
- AWS CLI Version Requirement (Critical)
- Must be >= 2.28.0 for AgentCore support
- Success = empty list or gateways; Failure = "Invalid choice" error
- For AgentCore features (Identity, Memory, Registry, demo agent):
- Agent Registry Enrollment (Preview Feature)
- Deployment Overview
- Phase 1: Infrastructure Deployment
- Before you run
- Run deploy.sh
- What Phase 1 deploys
- After Phase 1 — wait for OpenSearch
- Phase 2: Knowledge Base Setup
- Before you run
- Verify opensearch-py is installed
- Run deploy-phase2.sh
- What Phase 2 does
- Example CLI commands (for reference)
- First Login
- Post-Deployment: Enable Cost Allocation Tags (Manual)
- Business Unit Cost Attribution and Model Entitlement
- How a request gets attributed
- Adding a business unit or a model
- Per-BU Budget Enforcement
- View current spend vs limit for all teams (updated every 2 min)
- Change a team's budget limit immediately (no redeploy needed)
- Live walkthrough with token and cost numbers, for a demo:
- Cost table only, no invocations:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Deployment Overview

> Deployment is split into

### Features and capabilities: For AgentCore features (Identity, Memory, Registry, demo agent):

> pip3 install 'boto3>=1.43' 'bedrock-agentcore[strands-agents]>=1.0.3'

### Getting started and usage: Verify opensearch-py is installed

> pip3 install opensearch-py requests-aws4auth

### Architecture and design: Architecture

> The gateway supports two

### Limitations and security: Security Considerations

> Several security controls are

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 219,096 |
| Python | 187,154 |
| JavaScript | 18,556 |
| Dockerfile | 1,518 |
| CSS | 1,308 |
| HTML | 290 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: bootstrap, react, react-dom, react-router-dom, react-scripts
- custom-lambdas/create_ticket/requirements.txt (capture: captured)
- custom-lambdas/demo-agent/Dockerfile (capture: captured)
- custom-lambdas/demo-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, httpx, mcp, strands-agents
- custom-lambdas/search_kb/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-29T15:09:47Z
- Last pushed: 2026-12-01T18:55:27Z
- Topics: agents, llm-agents, tokenomics

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-ai-gateway)
- [README](https://github.com/aws-samples/sample-bedrock-ai-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-ai-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-ai-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
