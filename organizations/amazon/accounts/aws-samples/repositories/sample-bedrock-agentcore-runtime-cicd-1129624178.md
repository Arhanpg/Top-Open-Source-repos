# aws-samples/sample-bedrock-agentcore-runtime-cicd

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-runtime-cicd](https://github.com/aws-samples/sample-bedrock-agentcore-runtime-cicd)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-runtime-cicd/blob/main/README.md)
- README blob SHA: 9121b3700d4f77bed71010005d1e8a5fbd791394
- README bytes captured: 9783
- README truncated at capture limit: False
- Repository ID: 1129624178
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CI/CD pipeline for deploying AI Agents to Bedrock AgentCore Runtime

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:33:59+00:00

### Short excerpt (up to 300 words)

> This implementation provides enterprise-grade pip install -r agents/requirements.txt AWS Account with appropriate **Vulnerability Scanning**: Automatic ECR

### README headings

- AgentCore CI/CD Pipeline
- What This Solution Does
- Agent Capabilities
- Architecture Overview
- Detailed Steps:
- Quick Start Guide
- Prerequisites
- 1. Clone and Setup
- 2. Configure AWS Authentication
- Set up OIDC authentication (run once)
- 3. Add GitHub Secrets
- 4. Deploy Your Agent
- Simply push to main branch
- Project Structure
- Customizing Your Agent
- 1. Modifying Agent Behavior
- Add new tools
- Update system prompt
- 2. Environment Configuration
- In the Set environment variables step:
- Manual Operations
- 1. Local Testing
- Install dependencies
- 2. Manual Deployment
- Create IAM role
- Create Bedrock guardrail (optional)
- Deploy agent with container URI (auto-update enabled by default)
- Test deployment
- Clean up old ECR images
- Pipeline Architecture

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features & Optimizations

> This implementation provides enterprise-grade

### Getting started and usage: Install dependencies

> pip install -r agents/requirements.txt

### Technology and requirements: Prerequisites

> AWS Account with appropriate

### Limitations and security: 2. **Container Security**

> **Vulnerability Scanning**: Automatic ECR

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 45,920 |
| Dockerfile | 730 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- agents/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 21
- Last updated: 2026-11-04T00:14:54Z
- Last pushed: 2026-07-28T11:47:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-runtime-cicd)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-runtime-cicd/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-runtime-cicd/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-runtime-cicd/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
