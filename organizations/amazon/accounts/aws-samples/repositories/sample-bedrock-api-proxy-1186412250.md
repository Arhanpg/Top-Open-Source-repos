# aws-samples/sample-bedrock-api-proxy

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-api-proxy](https://github.com/aws-samples/sample-bedrock-api-proxy)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-api-proxy/blob/main/README.md)
- README blob SHA: b459a7a514ec60466d26d1981d9c9e4e1912c9a6
- README bytes captured: 32122
- README truncated at capture limit: False
- Repository ID: 1186412250
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:36:48+00:00

### Short excerpt (up to 300 words)

> A lightweight API translation git clone --recurse-submodules https://github.com/xiehust/sample-bedrock-api-proxy.git +----------------------------------------------------------+ +---------------------------+------------------------------+ v +----------------------------------------------------------+

### README headings

- 🔄 Bedrock API Proxy
- Overview
- Features
- Core
- Advanced
- Infrastructure
- Supported Models
- Quick Start
- Claude Code Setup
- 1. Create `~/.claude.json`
- 2. Create `~/.claude/settings.json`
- Claude Agent SDK
- Deployment
- Option 1: AWS ECS (Recommended)
- One-time per account/region
- First deploy: --all creates the Network, DynamoDB, Cognito and ECS stacks
- Subsequent deploys: application stack only (the default)
- EC2 launch type (enables PTC + dynamic filtering)
- Post-Deployment
- Create admin user
- Option 2: Local Development
- Install (the model-mappings/ submodule holds the offline default model-mapping snapshot)
- Setup DynamoDB tables and create API key
- Run
- Source-IP policy deployment checklist
- Per-key IP and model restrictions
- API Usage
- Anthropic SDK
- Non-streaming
- Streaming

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> A lightweight API translation

### Getting started and usage: Install (the model-mappings/ submodule holds the offline default model-mapping snapshot)

> git clone --recurse-submodules https://github.com/xiehust/sample-bedrock-api-proxy.git

### Architecture and design: Architecture

> +----------------------------------------------------------+ +---------------------------+------------------------------+ v +----------------------------------------------------------+

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,269,583 |
| TypeScript | 455,803 |
| Shell | 61,149 |
| JavaScript | 25,548 |
| Dockerfile | 7,303 |
| HTML | 879 |
| CSS | 689 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: anthropic, black, boto3, boto3-stubs, botocore, cryptography, docker, fastapi, httpx, hypothesis, moto, mypy, openai, opentelemetry-api, opentelemetry-exporter-otlp-proto-grpc, opentelemetry-exporter-otlp-proto-http, opentelemetry-sdk, pre-commit, prometheus-client, pydantic
- admin_portal/Dockerfile (capture: captured)
- agentcore-search-mcp/pyproject.toml (capture: captured) — dependency clues: botocore, httpx, mcp
- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, typescript
- admin_portal/frontend/package.json (capture: captured) — dependency clues: @tanstack/react-query, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, aws-amplify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, i18next, postcss, react, react-dom, react-i18next, react-router-dom, recharts, tailwindcss, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 49
- Forks at capture: 20
- Last updated: 2026-11-11T15:04:51Z
- Last pushed: 2026-11-12T00:50:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-api-proxy)
- [README](https://github.com/aws-samples/sample-bedrock-api-proxy/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-api-proxy/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-api-proxy/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
