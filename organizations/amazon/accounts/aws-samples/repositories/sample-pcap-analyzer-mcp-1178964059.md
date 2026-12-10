# aws-samples/sample-pcap-analyzer-mcp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pcap-analyzer-mcp](https://github.com/aws-samples/sample-pcap-analyzer-mcp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-pcap-analyzer-mcp/blob/main/README.md)
- README blob SHA: b8c8ee00c0a17c24d3afb4dd6997a0a34cff93e9
- README bytes captured: 23375
- README truncated at capture limit: False
- Repository ID: 1178964059
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:04:37+00:00

### Short excerpt (up to 300 words)

> This MCP server bridges uvx awslabs.pcap-analyzer-mcp-server@latest Add to Two deployment patterns are **Python 3.10+** **uv** —

### README headings

- PCAP Analyzer MCP Server
- ⚡ Quick Start
- Install (requires uv and tshark)
- Overview
- Architecture
- Architecture 1: Local — IDE + MCP Server + tshark
- Architecture 2: Cloud — AgentCore Gateway + Lambda
- Key Capabilities
- Prerequisites
- Packet Capture Permissions
- 📦 Installation Methods
- Option 1: One-Click Install
- Option 2: Kiro
- Option 3: AgentCore Gateway + Lambda (Cloud Deployment)
- Prerequisites
- Step 1: Create the Lambda Execution Role (IAM)
- Step 2: Create the Lambda Function
- Step 3: Deploy tshark Layer
- Step 4: Configure Inbound Authorization (OAuth2 via Amazon Cognito)
- Create User Pool
- Create Resource Server
- Create App Client
- Configure Domain
- Step 5: Configure Outbound Authorization (IAM)
- Step 6: Authorization Flow
- Step 7: PCAP Ingestion
- Step 8: Test the Integration
- Lambda Considerations
- Option 4: Manual Installation
- Using uvx (recommended)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This MCP server bridges

### Getting started and usage: Install (requires uv and tshark)

> uvx awslabs.pcap-analyzer-mcp-server@latest Add to

### Architecture and design: Architecture

> Two deployment patterns are

### Technology and requirements: Prerequisites

> **Python 3.10+** **uv** —

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 149,928 |
| Dockerfile | 3,793 |
| Shell | 869 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: mcp, psutil, pydantic, tomli

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 0
- Last updated: 2026-12-04T17:36:23Z
- Last pushed: 2026-12-03T16:40:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pcap-analyzer-mcp)
- [README](https://github.com/aws-samples/sample-pcap-analyzer-mcp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-pcap-analyzer-mcp/issues)
- [Releases](https://github.com/aws-samples/sample-pcap-analyzer-mcp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
