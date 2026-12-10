# aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway](https://github.com/aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway/blob/main/README.md)
- README blob SHA: a2b6a4fdb75a6699480fd80cc7ad5dca3bd2aeeb
- README bytes captured: 18768
- README truncated at capture limit: False
- Repository ID: 1364742770
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Per-user attribution, token budgets, model allowlists, and automatic downgrade for for AI Agents using Amazon Bedrock agentCore Gateway.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:07:50+00:00

### Short excerpt (up to 300 words)

> One AgentCore gateway with An AWS account with This sample governs who

### README headings

- Per-user governance for Amazon Bedrock AgentCore Gateway
- Controls
- Architecture
- Prerequisites
- Deploy the gateway
- Bedrock invocation logging
- Point your agent at it
- auth_token sends Authorization: Bearer <JWT>, which the gateway requires.
- Teardown
- Costs
- Security and responsible AI
- Model access path
- Prompt and response data
- Subject claim handling
- Input and output screening
- Automatic model downgrade
- Refusal responses
- Model allowlist
- Policy write access
- Security linting
- Known limitations
- Optional: demo web app
- Repository layout
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> One AgentCore gateway with

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security and responsible AI

> This sample governs who

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 480,587 |
| TypeScript | 405,091 |
| Shell | 70,906 |
| CSS | 39,379 |
| Dockerfile | 6,800 |
| HTML | 768 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/package.json (capture: captured) — dependency clues: @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, js-yaml, ts-node, typescript
- app/backend/requirements.txt (capture: captured)
- app/cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript
- app/frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, typescript, vite
- runtime/claudecode/Dockerfile (capture: captured)
- runtime/claudecode/requirements.txt (capture: captured) — dependency clues: annotated-types, anyio, bedrock-agentcore, boto3, botocore, click, h11, idna, jmespath, pydantic, pydantic_core, python-dateutil, s3transfer, six, starlette, typing-inspection, typing_extensions, urllib3, uvicorn, websockets

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-10-30T19:24:21Z
- Last pushed: 2026-11-16T12:47:02Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway)
- [README](https://github.com/aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-per-user-governance-for-bedrock-agentcore-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
