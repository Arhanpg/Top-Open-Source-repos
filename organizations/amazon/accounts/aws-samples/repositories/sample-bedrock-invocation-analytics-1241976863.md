# aws-samples/sample-bedrock-invocation-analytics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-invocation-analytics](https://github.com/aws-samples/sample-bedrock-invocation-analytics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-invocation-analytics/blob/main/README.md)
- README blob SHA: fae14bdb9cd6e5dfb12045e02cdd527f7833c134
- README bytes captured: 19824
- README truncated at capture limit: False
- Repository ID: 1241976863
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

📊 Multi-account analytics for Amazon Bedrock. Hub + Spoke architecture aggregates invocation logs across AWS accounts into DynamoDB; NiceGUI WebUI shows token usage, cost breakdown, latency, and TPOT in real time.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:44:24+00:00

### Short excerpt (up to 300 words)

> Summary cards: invocations, input/output uv sync Two-stage pipeline: **L1** (parse) AWS CDK CLI (npm See CONTRIBUTING for more

### README headings

- Bedrock Invocation Analytics
- Features
- Project Structure
- Architecture
- Prerequisites
- Deploy
- Install dependencies
- Deploy primary account (auto-bootstraps CDK if needed)
- Deploy spoke account(s)
- Deploy everything (recommended for updates)
- Deployed Resources
- Seed Pricing Data
- Reprice Past Usage
- WebUI
- Tests
- Cleanup
- Cost
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Summary cards: invocations, input/output

### Getting started and usage: Install dependencies

> uv sync

### Architecture and design: Architecture

> Two-stage pipeline: **L1** (parse)

### Technology and requirements: Prerequisites

> AWS CDK CLI (npm

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 260,967 |
| TypeScript | 85,609 |
| Shell | 8,170 |
| CSS | 1,232 |
| JavaScript | 895 |
| HTML | 380 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, pyyaml
- webui/package.json (capture: captured) — dependency clues: @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/global-styles, @tanstack/react-query, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, echarts, oxlint, react, react-dom, react-router, typescript, vite
- webui/api/requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, pyjwt

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-11-11T16:10:43Z
- Last pushed: 2026-11-11T15:10:47Z
- Topics: analytics, bedrock, cost-monitoring, dashboard, llm-observability, multi-account, serverless, token-usage

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-invocation-analytics)
- [README](https://github.com/aws-samples/sample-bedrock-invocation-analytics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-invocation-analytics/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-invocation-analytics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
