# aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway](https://github.com/aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway/blob/main/README.md)
- README blob SHA: 90c1dbee61a50a3f03036c61a36119bc6fda2683
- README bytes captured: 22968
- README truncated at capture limit: False
- Repository ID: 1380983659
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:27:37+00:00

### Short excerpt (up to 300 words)

> An agent on **AgentCore alt="AWS architecture connecting an An AWS account with **The agent never sees

### README headings

- Third-Party MCP Server Integration for Amazon Bedrock AgentCore Gateway
- Table of Contents
- Solution Overview
- Architecture Diagram
- System architecture
- Paid-call sequence
- AWS CDK and Constructs
- Prerequisites
- Customizing the Solution
- 1. The Gateway's outbound key(s). JSON key name must match `key_json_key` in infra/gateway.py.
- 2. Payment provider credentials (only needed if the third-party tools charge).
- Build and Deploy
- Constraints worth knowing
- Run an End-to-End Paid Call
- Connecting a Different MCP Server
- Development and Testing
- Security Considerations
- Acknowledgements
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> An agent on **AgentCore

### Architecture and design: System architecture

> alt="AWS architecture connecting an

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Security Considerations

> **The agent never sees

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 211,968 |
| TypeScript | 31,372 |
| Shell | 22,308 |
| Dockerfile | 3,490 |
| HTML | 321 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs, httpx
- src/web/package.json (capture: captured) — dependency clues: @privy-io/react-auth, @solana-program/memo, @solana-program/system, @solana-program/token, @solana/kit, @types/react, @types/react-dom, @vitejs/plugin-react, buffer, react, react-dom, typescript, vite
- src/fargate/stream_proxy/Dockerfile (capture: captured)
- src/agentcore/runtime/demo_agent/Dockerfile (capture: captured)
- src/agentcore/runtime/demo_agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, certifi, claude-agent-sdk, httpx, pyjwt, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-26T06:14:22Z
- Last pushed: 2026-11-21T00:41:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway)
- [README](https://github.com/aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-connect-mcp-server-with-bedrock-agentcore-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
