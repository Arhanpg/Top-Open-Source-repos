# aws-samples/sample-rca-deep-investigations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-rca-deep-investigations](https://github.com/aws-samples/sample-rca-deep-investigations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-rca-deep-investigations/blob/main/README.md)
- README blob SHA: 2252b6a19f44f8a2c6a7f71c9c0ef81619f32610
- README bytes captured: 10381
- README truncated at capture limit: False
- Repository ID: 1204829015
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deep Research pattern for root cause analysis using Amazon Bedrock and LangGraph with human-in-the-loop

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:55:11+00:00

### Short excerpt (up to 300 words)

> There are two ways flowchart TD A["Incident Report"] Python 3.11+ AWS account See CONTRIBUTING.md for reporting

### README headings

- Deep Research RCA Agent with Human-in-the-Loop
- Architecture
- Key Patterns Demonstrated
- Quick Start
- Prerequisites
- Local (requires Bedrock Knowledge Base)
- CLI — interactive HITL investigation
- Web UI — start API + frontend
- Deploy (full AWS stack)
- Recommended — handles all 8 steps automatically:
- Or deploy CDK directly (then manually ingest KB + upload logs):
- Scenarios
- Verifying Scenarios (E2E Tests)
- Adapting for Your Environment
- Project Structure
- Deployment Details
- Cost Estimation
- Local Mode — ~$1-5/month (+ Bedrock usage)
- Deploy Mode — ~$5-30/month (+ Bedrock usage)
- Optional: OpenSearch Serverless — add ~$350/month
- Cleanup
- Contributing
- Security
- License
- Related Resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> There are two ways

### Architecture and design: Architecture

> flowchart TD A["Incident Report"]

### Technology and requirements: Prerequisites

> Python 3.11+ AWS account

### Limitations and security: Security

> See CONTRIBUTING.md for reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 639,031 |
| TypeScript | 261,633 |
| Shell | 35,660 |
| JavaScript | 5,801 |
| Dockerfile | 1,468 |
| CSS | 1,039 |
| HTML | 369 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: PyJWT, boto3, fastapi, langchain-aws, langchain-core, langgraph, langgraph-checkpoint-aws, pydantic, pyyaml, slowapi, sse-starlette, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/auth, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, aws-amplify, postcss, react, react-dom, react-markdown, tailwindcss, typescript, vite
- deployment/agentcore/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, typescript
- patterns/rca-deep-research/Dockerfile (capture: captured)
- patterns/rca-deep-research/requirements.txt (capture: captured) — dependency clues: PyJWT, aiohttp, bedrock-agentcore, boto3, langchain, langchain-aws, langchain-community, langgraph, langgraph-checkpoint-aws, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 2
- Last updated: 2026-09-09T06:08:37Z
- Last pushed: 2026-04-23T10:30:42Z
- Topics: amazon-bedrock, aws, bedrock, deep-research, full-stack, fullstack, human-in-the-loop, langgraph, multi-agent, root-cause-analysis

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-rca-deep-investigations)
- [README](https://github.com/aws-samples/sample-rca-deep-investigations/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-rca-deep-investigations/issues)
- [Releases](https://github.com/aws-samples/sample-rca-deep-investigations/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
