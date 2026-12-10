# aws-samples/sample-opencode-on-amazon-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-opencode-on-amazon-bedrock-agentcore](https://github.com/aws-samples/sample-opencode-on-amazon-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-opencode-on-amazon-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 275bdebbe203afe9d38a02ca1b4b84c5665d43b3
- README bytes captured: 40161
- README truncated at capture limit: False
- Repository ID: 1272559809
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:44:37+00:00

### Short excerpt (up to 300 words)

> This sample runs OpenCode, python -m venv .venv graph TB subgraph Clients Python 3.12+ AWS CDK This sample is meant

### README headings

- OpenCode on AgentCore
- Overview
- Why
- AgentCore Capabilities Demonstrated
- Architecture
- Prerequisites
- Deployment
- 1. Install dependencies
- 2. Configure target account and region (pick one approach):
- Option A: Set in cdk.json context fields "account" and "region"
- Option B: Export environment variables:
- 3. Bootstrap CDK (first time only)
- 4. Deploy all stacks
- Or use the deploy script:
- ./scripts/deploy.sh
- 5. Create Cedar policies (managed via API due to CfnPolicy stabilization issues)
- Configuration reference
- Stack outputs
- Testing
- Unit tests (fast, no AWS credentials needed)
- Property-based tests (Hypothesis; may take longer)
- Everything
- Usage
- Create a Cognito user
- Register a GitHub OAuth App
- Connect an MCP client
- Smoke test (optional)
- AgentCore Deep Dives
- Runtime
- Gateway

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This sample runs OpenCode,

### Getting started and usage: 1. Install dependencies

> python -m venv .venv

### Architecture and design: Architecture

> graph TB subgraph Clients

### Technology and requirements: Prerequisites

> Python 3.12+ AWS CDK

### Limitations and security: Status and Limitations

> This sample is meant

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 995,445 |
| Shell | 20,291 |
| Dockerfile | 2,398 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-bedrock-agentcore-alpha, cdk-nag, cedarpy, constructs, httpx, hypothesis
- container/Dockerfile (capture: captured)
- container/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, fastmcp, opentelemetry-api, python-json-logger

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 1
- Last updated: 2026-11-19T21:07:11Z
- Last pushed: 2026-11-14T00:52:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-opencode-on-amazon-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-opencode-on-amazon-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-opencode-on-amazon-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-opencode-on-amazon-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
