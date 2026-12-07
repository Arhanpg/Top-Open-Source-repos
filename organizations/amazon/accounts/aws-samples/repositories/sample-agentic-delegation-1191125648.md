# aws-samples/sample-agentic-delegation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-delegation](https://github.com/aws-samples/sample-agentic-delegation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-delegation/blob/main/README.md)
- README blob SHA: a651c6e5323a825402b3d6cfbd8d848e62041f14
- README bytes captured: 9667
- README truncated at capture limit: False
- Repository ID: 1191125648
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference architecture for secure multi-agent delegation chains using Cedar-based permission attenuation on Amazon Bedrock AgentCore. Demonstrates scope narrowing, tamper-proof token chains, and audit logging across A2A agent interactions.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:08:22+00:00

### Short excerpt (up to 300 words)

> User (procurement-manager@acme.com) │ ▼ Python 3.12+ Node.js 18+ See CONTRIBUTING for more

### README headings

- Secure Multi-Agent Delegation Chains on AWS
- Important
- The Problem
- Architecture
- Quick Start
- 1. Run the demo (no AWS account needed)
- 2. Run the tests
- 3. Deploy to AWS
- Get the gateway ID from CDK output
- 4. Local multi-agent development (Docker)
- Project Structure
- How Delegation Works
- Scope Attenuation Rules
- Tamper Detection
- Cedar Policies
- Audit Dashboard
- AWS Services Used
- OWASP Agentic AI Risk Coverage
- Prerequisites
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> User (procurement-manager@acme.com) │ ▼

### Technology and requirements: Prerequisites

> Python 3.12+ Node.js 18+

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 84,501 |
| TypeScript | 18,721 |
| Dockerfile | 2,123 |
| Shell | 1,910 |
| JavaScript | 608 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: pytest
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- agents/coordinator/Dockerfile (capture: captured)
- agents/coordinator/requirements.txt (capture: captured) — dependency clues: a2a-sdk, bedrock-agentcore, boto3, strands-agents
- agents/pricing/Dockerfile (capture: captured)
- agents/pricing/requirements.txt (capture: captured) — dependency clues: a2a-sdk, boto3, google-adk, starlette, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2026-08-28T09:00:58Z
- Last pushed: 2026-07-24T05:02:41Z
- Topics: a2a, adk, agentcore, aws, bedrock, cdk, cedar, delegation, langgraph, mcp, multi-agent, reference-architecture, security, strands

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-delegation)
- [README](https://github.com/aws-samples/sample-agentic-delegation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-delegation/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-delegation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
