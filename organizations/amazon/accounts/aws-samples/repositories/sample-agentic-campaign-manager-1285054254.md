# aws-samples/sample-agentic-campaign-manager

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-campaign-manager](https://github.com/aws-samples/sample-agentic-campaign-manager)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-campaign-manager/blob/main/README.md)
- README blob SHA: 578ad221104743df234bba7da97e5579beae0fd3
- README bytes captured: 25651
- README truncated at capture limit: False
- Repository ID: 1285054254
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:56:58+00:00

### Short excerpt (up to 300 words)

> **Customer profile management** — Prerequisites: Node.js 18+, Python

### README headings

- Agentic Campaign Manager
- What this is
- Tech stack
- What it does
- Architecture
- Frontend
- AgentCore Runtime, Strands Agents SDK, Guardrails
- Campaign specialist
- Segmentation specialist
- Email template specialist
- Campaign scheduling specialist
- Analytics specialist
- Per-flow detail
- Quick start
- 1. Deploy the backend (AgentCore + storage + auth + edge + WAF + SPA bucket)
- 2. Build and publish the React SPA to the CloudFront-fronted bucket
- 3. Create a Cognito user to sign in with
- 4. (Demo data) Generate sample customers
- 5. (Demo data) Load into Iceberg + DynamoDB cache
- Windows (no `make`)
- 1. Deploy
- 2. Build + publish the SPA (run setup-env.sh under Git Bash / WSL, or
- set the env vars manually from the stack outputs)
- 3. Create a Cognito user
- 4-5. Demo data
- Local development
- Stack inventory
- Repo layout
- Common operations
- Configuration

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> **Customer profile management** —

### Getting started and usage: Quick start

> Prerequisites: Node.js 18+, Python

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 899,149 |
| TypeScript | 523,865 |
| CSS | 35,995 |
| Makefile | 4,886 |
| Shell | 4,278 |
| Dockerfile | 1,224 |
| JavaScript | 776 |
| HTML | 373 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, typescript
- agentcore-source/Dockerfile (capture: captured)
- agentcore-source/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, aws-opentelemetry-distro, boto3, botocore, fastapi, python-ulid, strands-agents, structlog, uvicorn
- customer-data/requirements.txt (capture: captured) — dependency clues: boto3, pandas
- frontend/package.json (capture: captured) — dependency clues: @ag-ui/client, @copilotkit/react-core, @copilotkit/react-ui, @tanstack/react-query, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, date-fns, eslint, lucide-react, oidc-client-ts, react, react-dom, react-vega, typescript, vega, vega-lite, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 2
- Last updated: 2026-06-30T17:18:51Z
- Last pushed: 2026-09-13T22:43:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-campaign-manager)
- [README](https://github.com/aws-samples/sample-agentic-campaign-manager/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-campaign-manager/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-campaign-manager/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
