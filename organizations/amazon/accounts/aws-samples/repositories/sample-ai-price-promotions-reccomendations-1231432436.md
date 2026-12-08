# aws-samples/sample-ai-price-promotions-reccomendations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-price-promotions-reccomendations](https://github.com/aws-samples/sample-ai-price-promotions-reccomendations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-price-promotions-reccomendations/blob/main/README.md)
- README blob SHA: da8dbb062908728685db3e6e8e4010fe0651f74d
- README bytes captured: 35173
- README truncated at capture limit: False
- Repository ID: 1231432436
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI-driven multi-agent system that determines optimal retail product pricing and generates personalized customer offers.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:06:16+00:00

### Short excerpt (up to 300 words)

> graph TB subgraph Frontend["React AWS CLI configured with export DEMO_PASSWORD='YourSecureP@ss1' ./scripts/deploy.sh --region

### README headings

- Retail Pricing Agent — Powered by Amazon Bedrock AgentCore
- Problem Statement
- Business Value Proposition
- Architecture
- Agent Chain Flow
- Data Model
- Data Storage
- Project Structure
- Scripts
- `scripts/deploy.sh` — Full Backend Deployment
- Full deploy (set DEMO_PASSWORD first)
- Deploy without images (faster, ~5 min instead of ~15 min)
- Deploy with a specific account
- Skip seed data entirely (reuse existing S3 data)
- `scripts/deploy-frontend.sh` — Frontend Deployment
- `scripts/cleanup.sh` — Full Backend Teardown
- Full cleanup
- Cleanup but keep local files (seed_output, deployment.json, etc.)
- `scripts/cleanup-frontend.sh` — Frontend Teardown
- Quick Start
- Prerequisites
- Deploy Backend
- Set your AWS account ID (required)
- Set the demo user password (required — not hardcoded for security)
- Run the Frontend Locally
- Open http://localhost:3000
- Login: demo@example.com / <password you set in DEMO_PASSWORD>
- Deploy Frontend to AWS
- Deploys to CloudFront — URL printed at the end
- Teardown

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> graph TB subgraph Frontend["React

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Set the demo user password (required — not hardcoded for security)

> export DEMO_PASSWORD='YourSecureP@ss1' ./scripts/deploy.sh --region

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 174,453 |
| Python | 168,489 |
| Shell | 46,561 |
| JavaScript | 847 |
| HTML | 388 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pricing-agent-agentcore/requirements.txt (capture: captured) — dependency clues: Pillow, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, requests, strands-agents, strands-agents-tools
- pricing-agent-ui/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @cloudscape-design/components, @cloudscape-design/global-styles, @eslint/js, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, @xyflow/react, aws-amplify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, i18next, i18next-browser-languagedetector, jotai, motion, react, react-dom
- pricing-agent-agentcore/proxy_lambda/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-02T19:26:55Z
- Last pushed: 2026-12-04T09:17:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-price-promotions-reccomendations)
- [README](https://github.com/aws-samples/sample-ai-price-promotions-reccomendations/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-price-promotions-reccomendations/issues)
- [Releases](https://github.com/aws-samples/sample-ai-price-promotions-reccomendations/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
