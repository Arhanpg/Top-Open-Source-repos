# aws-samples/sample-aerospace-events-agents-digital-thread

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aerospace-events-agents-digital-thread](https://github.com/aws-samples/sample-aerospace-events-agents-digital-thread)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aerospace-events-agents-digital-thread/blob/main/README.md)
- README blob SHA: 523ad268ad769e98f476c97ee61bb5cfd02c08cd
- README bytes captured: 17277
- README truncated at capture limit: False
- Repository ID: 1369503535
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Event-driven aerospace digital thread on AWS: a quality defect cascades through 10 mock source systems, a Neptune knowledge graph and 10 Strands agents on Bedrock AgentCore (A2A, MCP, AG-UI) with human-in-the-loop decisions. CDK, MSK, EventBridge, Athena/Iceberg. Non-production sample.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:32:14+00:00

### Short excerpt (up to 300 words)

> graph LR subgraph Sources An AWS account and See CONTRIBUTING.md for how

### README headings

- Aerospace Events Agents Digital Thread
- What it looks like
- Program Context
- Functional Architecture
- Technical Architecture (AWS)
- Prerequisites
- Deploy
- Teardown
- Project Structure
- ISA-95:2018 Migration
- Run the demo
- Open http://localhost:5173 and sign in (Cognito user demo@ares1.test).
- Key Design Principles
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Functional Architecture

> graph LR subgraph Sources

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> See CONTRIBUTING.md for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 602,921 |
| Python | 435,431 |
| HTML | 50,022 |
| Shell | 14,848 |
| JavaScript | 10,558 |
| CSS | 6,288 |
| Dockerfile | 2,338 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/agents/Dockerfile (capture: captured)
- src/frontend/package.json (capture: captured) — dependency clues: @ag-ui/client, @aws-amplify/api-graphql, @aws-amplify/auth, @aws-crypto/sha256-js, @aws-sdk/client-iot, @eslint/js, @smithy/protocol-http, @smithy/signature-v4, @tailwindcss/vite, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, @xyflow/react, aws-amplify, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, lucide-react
- src/generators/Dockerfile (capture: captured)
- src/generators/requirements.txt (capture: captured) — dependency clues: boto3, matplotlib
- src/infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, esbuild, source-map-support, ts-node, typescript, yaml
- src/agents/agui-analytics/requirements.txt (capture: captured) — dependency clues: ag-ui-strands, boto3, fastapi, requests, strands-agents, strands-agents-tools, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-14T13:25:51Z
- Last pushed: 2026-12-04T15:11:45Z
- Topics: a2a, aerospace, agentic-ai, ai-agents, amazon-bedrock, aws, aws-cdk, bedrock-agentcore, digital-thread, event-driven-architecture, generative-ai, human-in-the-loop, iot, kafka, knowledge-graph, llm, manufacturing, mcp, multi-agent, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aerospace-events-agents-digital-thread)
- [README](https://github.com/aws-samples/sample-aerospace-events-agents-digital-thread/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aerospace-events-agents-digital-thread/issues)
- [Releases](https://github.com/aws-samples/sample-aerospace-events-agents-digital-thread/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
