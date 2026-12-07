# aws-samples/sample-agent-rca-smartmanuf

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-rca-smartmanuf](https://github.com/aws-samples/sample-agent-rca-smartmanuf)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-rca-smartmanuf/blob/main/README.md)
- README blob SHA: 4f8b9104d1e15044f666865b109f87fd2b52bc3c
- README bytes captured: 7054
- README truncated at capture limit: False
- Repository ID: 1183332971
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:45:34+00:00

### Short excerpt (up to 300 words)

> graph LR Client["Invoking Client<br/>(AgentCore AWS account with Bedrock See CONTRIBUTING for more

### README headings

- Manufacturing RCA Agent
- Problem
- Architecture
- Investigation Pipeline
- Sample Data
- Prerequisites
- Quick Start
- 1. Set your AWS account ID (find it with: aws sts get-caller-identity --query Account --output text)
- 2. Deploy everything (infra + data + agent + smoke test)
- Running individual steps
- Testing the agent
- Local Development
- Configuration Reference
- Teardown
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> graph LR Client["Invoking Client<br/>(AgentCore

### Technology and requirements: Prerequisites

> AWS account with Bedrock

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 58,110 |
| Shell | 4,195 |
| TypeScript | 3,595 |
| JavaScript | 3,166 |
| Dockerfile | 472 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3
- infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, cdklabs.generative-ai-cdk-constructs, constructs, pytest
- agentcore/cdk/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript
- app/RCAAgent/Dockerfile (capture: captured)
- app/RCAAgent/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, pytest, pytest-asyncio, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-11-18T04:42:04Z
- Last pushed: 2026-08-05T02:33:06Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-rca-smartmanuf)
- [README](https://github.com/aws-samples/sample-agent-rca-smartmanuf/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-rca-smartmanuf/issues)
- [Releases](https://github.com/aws-samples/sample-agent-rca-smartmanuf/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
