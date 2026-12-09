# aws-samples/sample-EBS-Agentic-AI-Finance

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-EBS-Agentic-AI-Finance](https://github.com/aws-samples/sample-EBS-Agentic-AI-Finance)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-EBS-Agentic-AI-Finance/blob/main/README.md)
- README blob SHA: 36de06c1d20901f7a259dbc6c75862ea037f8338
- README bytes captured: 26934
- README truncated at capture limit: False
- Repository ID: 1332245897
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:42:49+00:00

### Short excerpt (up to 300 words)

> **Secrets**: runtime application/database credentials Finance teams on EBS **Two VPCs, connected over deploy.sh provisions the AWS **Secrets**: runtime application/database credentials

### README headings

- EBS Agentic AI — Finance (Oracle 26ai)
- What it does
- Value proposition
- Architecture
- Screens
- Layout
- Configuration & secrets
- Step 1 — create your config
- Step 2 — replace every `<...>` placeholder with a value from *your* environment
- Step 3 — push secrets
- Deploy — run in this order
- ONE command does it all: secrets, DB + P2P layers, in-DB embedding model, stack, Lambdas,
- UI, Cognito logins, and the AgentCore agent. No separate scripts to run afterwards.
- Stage order: secrets → db-user → database → onnx → database-p2p → infra → lambda → frontend → rbac → agentcore
- When it finishes, deploy.sh prints your CloudFront app URL and demo usernames. Open it and
- sign in with the password configured at rbac.demo_password in deploy-config.json.
- Prerequisites
- 1. Oracle E-Business Suite 12.2.x (the ERP)
- 2. Oracle Database 26ai (the ERP database, with AI features)
- 3. AWS account
- 4. Local toolchain (to run the deploy)
- Optional / advanced (everything required is already in `./deploy.sh`)
- Security posture (summary)
- Notes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Security posture (summary)

> **Secrets**: runtime application/database credentials

### Features and capabilities: What it does

> Finance teams on EBS

### Architecture and design: Architecture

> **Two VPCs, connected over

### Technology and requirements: Prerequisites

> deploy.sh provisions the AWS

### Limitations and security: Security posture (summary)

> **Secrets**: runtime application/database credentials

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 206,187 |
| Shell | 112,138 |
| JavaScript | 87,611 |
| PLSQL | 72,773 |
| CSS | 19,772 |
| Dockerfile | 3,143 |
| HTML | 382 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, numpy, oracledb, requests, strands-agents, strands-agents-tools
- agentcore_version/Dockerfile (capture: captured)
- agentcore_version/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, mcp, numpy, oracledb, requests, strands-agents, strands-agents-tools
- frontend/package.json (capture: captured) — dependency clues: amazon-cognito-identity-js, react, react-dom, react-scripts, recharts
- collections_agent/lambda/requirements.txt (capture: captured) — dependency clues: oracledb, requests
- frontend/lambda/requirements.txt (capture: captured) — dependency clues: PyJWT

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-11-30T16:39:49Z
- Last pushed: 2026-11-30T17:16:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-EBS-Agentic-AI-Finance)
- [README](https://github.com/aws-samples/sample-EBS-Agentic-AI-Finance/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-EBS-Agentic-AI-Finance/issues)
- [Releases](https://github.com/aws-samples/sample-EBS-Agentic-AI-Finance/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
