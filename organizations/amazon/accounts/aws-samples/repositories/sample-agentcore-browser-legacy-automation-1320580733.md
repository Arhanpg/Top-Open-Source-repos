# aws-samples/sample-agentcore-browser-legacy-automation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-browser-legacy-automation](https://github.com/aws-samples/sample-agentcore-browser-legacy-automation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-browser-legacy-automation/blob/main/README.md)
- README blob SHA: 761e34c8a130b39504bc232f9ebbe192bc4734b3
- README bytes captured: 25868
- README truncated at capture limit: False
- Repository ID: 1320580733
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:57:34+00:00

### Short excerpt (up to 300 words)

> The reference implementation ships A reference implementation of AWS account with Amazon

### README headings

- AI-Powered Digital Worker — Public Reference Architecture
- Architecture
- Chat flow
- Human-in-the-loop
- Prerequisites
- Quick start
- 1. Clone and check prerequisites
- Confirm AWS CLI is authenticated
- Confirm Docker is running
- Confirm toolchain versions
- 2. Fill in `terraform.tfvars`
- 3. Deploy infrastructure
- Pass 1 — create ECR repositories only.
- 4. Deploy the UI
- Rebuild and push the browser-agent image (then trigger an AgentCore update)
- Rebuild and push the gateway image (then trigger an ECS rolling deploy)
- Rebuild and redeploy just the UI
- 5. Sign in and try it
- Grab the CloudFront URL
- Create a Cognito user (replace placeholders with your values)
- TLS for the gateway
- Path 1 — Route 53 + auto-managed cert (recommended)
- Path 2 — bring your own cert (DNS outside Route 53)
- Path 3 — HTTP-only (development only)
- Directory layout
- Switching identity providers
- Switching the session store
- `memory`
- `dynamodb`
- `s3`

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> The reference implementation ships

### Architecture and design: AI-Powered Digital Worker — Public Reference Architecture

> A reference implementation of

### Technology and requirements: Prerequisites

> AWS account with Amazon

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 646,178 |
| TypeScript | 420,532 |
| HCL | 197,738 |
| Shell | 79,331 |
| CSS | 44,318 |
| JavaScript | 18,083 |
| Dockerfile | 6,084 |
| HTML | 1,059 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- browser-agent-container/Dockerfile (capture: captured)
- browser-agent-container/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, hypothesis, nest-asyncio, playwright, pydantic, pylint, pytest, pytest-asyncio, python-dotenv, strands-agents, strands-agents-tools
- browser-agent-container/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, nest-asyncio, playwright, pydantic, strands-agents, strands-agents-tools
- chat-bot-ui/package.json (capture: captured) — dependency clues: @babel/core, @babel/eslint-parser, @babel/preset-env, @babel/preset-react, @babel/preset-typescript, @emotion/react, @emotion/styled, @mui/icons-material, @mui/material, @svgr/webpack, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/jest, @types/react, @types/react-dom, @types/react-router-dom, @types/react-syntax-highlighter, @types/uuid, babel-jest
- gateway-container/Dockerfile (capture: captured)
- gateway-container/pyproject.toml (capture: captured) — dependency clues: hypothesis, pydantic, pylint, pytest, python-dotenv, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-12-02T00:16:16Z
- Last pushed: 2026-12-02T06:49:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-browser-legacy-automation)
- [README](https://github.com/aws-samples/sample-agentcore-browser-legacy-automation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-browser-legacy-automation/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-browser-legacy-automation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
