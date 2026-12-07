# aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo](https://github.com/aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo/blob/main/README.md)
- README blob SHA: 0d5ee1c81a8e3010f2795f6e080952fb1df81f91
- README bytes captured: 6070
- README truncated at capture limit: False
- Repository ID: 1198046087
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:27:58+00:00

### Short excerpt (up to 300 words)

> python3 -m venv venv ./run_local.sh Open **http://localhost:3001** in **AWS CLI** configured with **Cognito token expiry**: Bearer

### README headings

- AG-UI + MCP Elicitation & Sampling Demo on AgentCore
- Key Features Demonstrated
- Project Structure
- Prerequisites
- Local Development
- 1. Create Python venv and install dependencies
- 2. Install frontend dependencies
- 3. Deploy Cognito (one-time setup)
- 4. Start all components
- Demo Walkthrough
- Deploy to AgentCore Runtime
- Deploy
- Test the deployed solution
- Get a fresh Cognito token (tokens expire after 1 hour)
- Start frontend
- Open http://localhost:3001
- First request may take 15-20s for AgentCore cold start
- Incremental deployment
- Teardown
- Configuration
- Known Limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Create Python venv and install dependencies

> python3 -m venv venv

### Architecture and design: 4. Start all components

> ./run_local.sh Open **http://localhost:3001** in

### Technology and requirements: Prerequisites

> **AWS CLI** configured with

### Limitations and security: Known Limitations

> **Cognito token expiry**: Bearer

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 56,621 |
| TypeScript | 28,991 |
| Shell | 16,948 |
| HTML | 489 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, ag-ui-strands, boto3, fastapi, fastmcp, requests, strands-agents, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @copilotkit/react-core, @copilotkit/react-ui, @copilotkit/runtime, @types/express, @types/react, @types/react-dom, @vitejs/plugin-react, express, react, react-dom, tsx, typescript, vite
- mcp_server/requirements.txt (capture: captured) — dependency clues: boto3, fastmcp, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-05-23T18:38:03Z
- Last pushed: 2026-06-30T15:18:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo)
- [README](https://github.com/aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-runtime-agui-stateful-mcp-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
