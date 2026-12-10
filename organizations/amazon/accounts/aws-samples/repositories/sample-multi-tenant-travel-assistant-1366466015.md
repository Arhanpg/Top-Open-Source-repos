# aws-samples/sample-multi-tenant-travel-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-tenant-travel-assistant](https://github.com/aws-samples/sample-multi-tenant-travel-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-tenant-travel-assistant/blob/main/README.md)
- README blob SHA: 352cc29c99051e9b322594bfe0ac7321a11bf9fe
- README bytes captured: 72626
- README truncated at capture limit: False
- Repository ID: 1366466015
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Tenant isolation for an agentic AI application on Amazon Bedrock AgentCore. Two tenants, one pooled serverless deployment, and isolation enforced where the model cannot influence it.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:03:49+00:00

### Short excerpt (up to 300 words)

> Two travelers ask the **Only agent/ is containerized.** ./deploy.sh checks all of Things this sample does

### README headings

- Multi-tenant travel assistant on Amazon Bedrock AgentCore
- Overview
- Use case details
- AgentCore services used
- The thing worth reading the code for
- What the assistant actually does
- The two tenants, and the three people
- Traveler and arranger
- Architecture
- Repository layout
- Prerequisites
- Deploy
- Going private later is an upgrade, not a redeploy
- The first deploy runs the agent step twice, on purpose
- Nothing in this repo names an account
- Try it
- Sample prompts
- What to watch for, rather than just read
- Verify it
- Score it
- Cost
- Configure this profile for the Organizations payer/management account.
- Optional: recover eligible tagged spend. Use the first day of the month you need.
- Clean up
- Honest limitations
- Pooled tenancy, and when to choose silos instead
- Further reading
- Related samples in the AgentCore samples repository
- License
- Handling real traveler data

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Two travelers ask the

### Architecture and design: Architecture

> **Only agent/ is containerized.**

### Technology and requirements: Prerequisites

> ./deploy.sh checks all of

### Limitations and security: Honest limitations

> Things this sample does

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,465,920 |
| TypeScript | 374,578 |
| Shell | 55,728 |
| JavaScript | 48,776 |
| CSS | 22,997 |
| Jinja | 7,780 |
| HTML | 2,488 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, boto3, fastapi, mangum, pydantic, starlette
- conversation-api/pyproject.toml (capture: captured) — dependency clues: uvicorn
- evaluation/pyproject.toml (capture: captured) — dependency clues: boto3, pyyaml
- frontend/package.json (capture: captured) — dependency clues: @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, oxlint, react, react-dom, react-markdown, remark-breaks, remark-gfm, typescript, vite
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, prettier, typescript
- tools/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-11T21:04:01Z
- Last pushed: 2026-11-24T08:45:37Z
- Topics: agentic-ai, amazon-bedrock, amazon-bedrock-agentcore, aws-cdk, cedar-policy, multi-tenancy, rag, sample-code, strands-agents, tenant-isolation

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-tenant-travel-assistant)
- [README](https://github.com/aws-samples/sample-multi-tenant-travel-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-tenant-travel-assistant/issues)
- [Releases](https://github.com/aws-samples/sample-multi-tenant-travel-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
