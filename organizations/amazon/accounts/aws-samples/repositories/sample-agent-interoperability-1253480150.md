# aws-samples/sample-agent-interoperability

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-interoperability](https://github.com/aws-samples/sample-agent-interoperability)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-interoperability/blob/main/README.md)
- README blob SHA: af18d3a8851ca85414d123acda51a5b0e85b040d
- README bytes captured: 16833
- README truncated at capture limit: False
- Repository ID: 1253480150
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-cloud AI agent interoperability sample. Google ADK and Strands Agents on Amazon Bedrock AgentCore Runtime, exposed via the A2A protocol, with tools served through Bedrock AgentCore Gateway and MCP. Consumed from a React frontend and Gemini Enterprise.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:40:14+00:00

### Short excerpt (up to 300 words)

> Open docs/architecture.html in a This is a sample

### README headings

- AWS × GCP Agent Interoperability Demo
- Why This Matters
- Architecture
- Prerequisites
- AWS
- Google Cloud
- Tools
- Deployment
- 1. CDK Infrastructure (AWS)
- First deploy — creates Cognito pool + M2M client (no secret needed yet)
- Retrieve the M2M client secret (created by CDK, stored in Cognito)
- Deploy all stacks (pass M2M secret + Google API key)
- 2. Gateway Wiring (one-time, after MCP Server A is deployed)
- 3. Gemini Enterprise (GCP)
- Set variables
- Create authorization resource (one per agent)
- Register agent
- List agents
- 4. React Frontend
- Project Structure
- Key Technical Details
- Security Considerations
- Inter-Cloud Connectivity

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Open docs/architecture.html in a

### Limitations and security: Security Considerations

> This is a sample

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 134,124 |
| TypeScript | 68,426 |
| Shell | 4,924 |
| JavaScript | 4,235 |
| Dockerfile | 1,694 |
| CSS | 1,662 |
| HTML | 360 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @tailwindcss/vite, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, tailwindcss, typescript, typescript-eslint, vite
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- src/gemini-proxy/requirements.txt (capture: captured) — dependency clues: PyJWT
- src/mcp-server-direct/Dockerfile (capture: captured)
- src/mcp-server-direct/requirements.txt (capture: captured) — dependency clues: mcp, starlette, uvicorn
- src/mcp-server-gateway/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-21T00:37:35Z
- Last pushed: 2026-08-12T03:27:53Z
- Topics: a2a-protocol, agentcore, agents, aws, bedrock, claude, gcp, gemini, gemini-enterprise, google-adk, mcp, multi-cloud, sample, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-interoperability)
- [README](https://github.com/aws-samples/sample-agent-interoperability/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-interoperability/issues)
- [Releases](https://github.com/aws-samples/sample-agent-interoperability/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
