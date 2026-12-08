# aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers](https://github.com/aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers/blob/main/README.md)
- README blob SHA: bc0db4448e14bce6d93470bd5040ea44870eee90
- README bytes captured: 40354
- README truncated at capture limit: False
- Repository ID: 1310037556
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:15:36+00:00

### Short excerpt (up to 300 words)

> This sample implements a pip install -r requirements.txt ┌─────────────────────────────────────────────────────────────────────────────┐ │ Autonomous BI pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- Generate Autonomous Business Insights with AI Agent and MCP Servers
- Overview
- Architecture
- Sequence Diagrams
- What This Sample Implements
- Prerequisites
- All Modes (Required)
- Additional for Live Data Mode
- Additional for Pre-built MCP Mode
- Supported Regions
- Credential Verification
- Verify CLI access
- Verify Bedrock model access (should list Claude Sonnet)
- Deployment
- Option 1: Local Demo with Web UI (Recommended)
- 1. Clone the repository
- 2. Create and activate virtual environment
- 3. Install dependencies
- 4. Configure environment
- Edit .env:
- - Set AWS_REGION if not us-east-1
- - SIMULATION_MODE=true  (already set in .env.example)
- - DATA_MODE=simulated   (already set in .env.example)
- 5. Start MCP servers (keep this terminal running)
- 6. In a new terminal, launch the web UI
- Option 1b: CLI Mode
- With MCP servers running in another terminal:
- Option 2: Live Data (Full AWS Infrastructure)
- 1. Deploy all infrastructure (takes ~15 minutes)
- 2. Get stack outputs and configure .env

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This sample implements a

### Getting started and usage: 3. Install dependencies

> pip install -r requirements.txt

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────────────┐ │ Autonomous BI

### Technology and requirements: 3. Install dependencies

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 423,133 |
| Shell | 3,200 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: boto3, mcp, pydantic, pydantic-settings, python-dotenv, strands-agents, strands-agents-evals, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-08-24T12:57:16Z
- Last pushed: 2026-10-19T20:35:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers)
- [README](https://github.com/aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers/issues)
- [Releases](https://github.com/aws-samples/sample-autonomous-business-insights-with-ai-agent-and-mcp-servers/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
