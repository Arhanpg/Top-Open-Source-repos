# microsoft/mcp-gateway

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mcp-gateway](https://github.com/microsoft/mcp-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mcp-gateway/blob/main/README.md)
- README blob SHA: a422673c25a9bfb74be2fdda95a83d909cf2bc6d
- README bytes captured: 32905
- README truncated at capture limit: False
- Repository ID: 983666406
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

MCP Gateway is a reverse proxy and management layer for MCP servers, enabling scalable, session-aware stateful routing and lifecycle management of MCP servers in Kubernetes environments.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:45:37+00:00

### Short excerpt (up to 300 words)

> This project provides: A The numbered steps below flowchart LR subgraph Clients["

### README headings

- MCP Gateway
- Table of Contents
- Overview
- Key Concepts
- Architecture
- Features
- Control Plane – RESTful APIs for MCP Server Management
- MCP Server Management (Adapters)
- Tool Registration and Management
- Agent and Session Management (Preview, opt-in)
- Data Plane – Gateway Routing for MCP Servers
- Direct MCP Server Access
- Dynamic Tool Routing via Tool Gateway Router
- Authentication & Authorization Support
- Additional Capabilities
- Tool Registration and Dynamic Routing
- How It Works
- Agents and Sessions (Preview)
- Enabling
- Defining an agent
- Running a session
- Built-in tools and limits
- Getting Started - Local Deployment
- 1. Prepare Local Development Environment
- 2. Run Local Docker Registry
- 3. Build & Publish MCP Server Images
- 4. Build & Publish MCP Gateway and Tool Gateway Router
- 5. Deploy MCP Gateway to Kubernetes Cluster
- 6. Enable Port Forwarding
- 7. Test the API - MCP Server Management

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project provides: A

### Getting started and usage: Getting Started - Local Deployment

> The numbered steps below

### Architecture and design: Architecture

> flowchart LR subgraph Clients["

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 656,101 |
| TypeScript | 140,737 |
| JavaScript | 26,085 |
| PowerShell | 25,226 |
| Bicep | 23,217 |
| Python | 20,827 |
| Dockerfile | 2,923 |
| CSS | 415 |
| HTML | 388 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- dotnet/Microsoft.McpGateway.sln (capture: captured)
- portal/package.json (capture: captured) — dependency clues: @azure/msal-browser, @azure/msal-react, @fluentui/react-components, @fluentui/react-icons, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, eventsource-parser, react, react-dom, react-router-dom, typescript, vite
- sample-servers/mcp-example/Dockerfile (capture: captured)
- sample-servers/mcp-example/requirements.txt (capture: captured) — dependency clues: fastmcp
- sample-servers/mcp-proxy/Dockerfile (capture: captured)
- sample-servers/mcp-proxy/requirements.txt (capture: captured) — dependency clues: azure-identity, azure-keyvault-secrets, fastmcp, httpx2

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 928
- Forks at capture: 97
- Last updated: 2026-11-26T01:54:55Z
- Last pushed: 2026-11-21T21:46:59Z
- Topics: ai, api-gateway, arm-deployments, asp-net-core, azure, bicep, cloud-computing, cloud-computing-service, csharp, docker, gateway, infrastructure-as-code, kubernetes, llm, mcp, powershell, restful-api

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mcp-gateway)
- [README](https://github.com/microsoft/mcp-gateway/blob/main/README.md)
- [Issues](https://github.com/microsoft/mcp-gateway/issues)
- [Releases](https://github.com/microsoft/mcp-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
