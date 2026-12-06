# SAP/aas-mcp-server

- Company: SAP
- GitHub account: [https://github.com/SAP](https://github.com/SAP)
- Mapping status: verified
- Repository: [SAP/aas-mcp-server](https://github.com/SAP/aas-mcp-server)
- Default branch: main
- README: [Open upstream README](https://github.com/SAP/aas-mcp-server/blob/main/README.md)
- README blob SHA: 8756bf541df0d1c2e1f0738f1f45384984871c15
- README bytes captured: 37981
- README truncated at capture limit: False
- Repository ID: 1237483517
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AAS MCP adapter that exposes configured Asset Administration Shell APIs as Model Context Protocol tools, enabling LLM agents to interact with any AAS-compliant backend.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T10:45:07+00:00

### Short excerpt (up to 300 words)

> An AAS MCP adapter pip install -e . The server acts as 1. **AAS OpenAPI Specifications** **Read-only by default** -

### README headings

- AAS MCP Server
- About this project
- Requirements and Setup
- Prerequisites
- Setup
- Configuration
- Basic (Official Spec Only)
- Filtered (Implementation-Specific)
- With Curation (Wildcards Supported)
- MCP Client Configuration
- Claude Desktop
- Claude CLI (Claude Code)
- OpenCode
- Docker Usage
- Basic (stdio — local use, no auth)
- HTTP Transport with OAuth 2.1
- Custom Config Path
- Outbound AAS Request Headers
- Forward selected inbound HTTP headers
- Claude Code HTTP client with a user subscription key
- OAuth 2.1 Authorization
- Environment variables
- How it works
- Audit Logging
- OpenTelemetry Tracing
- Log correlation
- OpenTelemetry Metrics
- Health Checks
- Docker Compose
- Kubernetes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About this project

> An AAS MCP adapter

### Getting started and usage: Or install locally

> pip install -e .

### Architecture and design: How it works

> The server acts as

### Technology and requirements: Prerequisites

> 1. **AAS OpenAPI Specifications**

### Limitations and security: Security / Disclosure

> **Read-only by default** -

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 607,510 |
| Shell | 23,001 |
| Dockerfile | 1,704 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: asyncpg, cryptography, fastmcp, httpx2, mcp, oas-patch, opentelemetry-exporter-otlp-proto-http, opentelemetry-sdk, py-key-value-aio, pyyaml, redis

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 10
- Forks at capture: 7
- Last updated: 2026-12-05T10:54:47Z
- Last pushed: 2026-12-03T19:50:47Z
- Topics: aas, ai-agent, asset-administration-shell, digital-twin, idta, industry-4-0, llm, mcp, model-context-protocol, openapi, python, sap-bnac

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/SAP/aas-mcp-server)
- [README](https://github.com/SAP/aas-mcp-server/blob/main/README.md)
- [Issues](https://github.com/SAP/aas-mcp-server/issues)
- [Releases](https://github.com/SAP/aas-mcp-server/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
