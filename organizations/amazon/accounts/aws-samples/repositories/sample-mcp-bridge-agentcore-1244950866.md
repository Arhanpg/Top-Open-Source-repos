# aws-samples/sample-mcp-bridge-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-bridge-agentcore](https://github.com/aws-samples/sample-mcp-bridge-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-bridge-agentcore/blob/main/README.md)
- README blob SHA: a7c86d3160cd630f654e6d1d696c884cb250a599
- README bytes captured: 8989
- README truncated at capture limit: False
- Repository ID: 1244950866
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:12:03+00:00

### Short excerpt (up to 300 words)

> git clone <this-repo> cd ┌──────────────────────────── User's Machine ────────────────────────────┐ Python 3.10+ Node.js 20+ This is a simplified

### README headings

- MCP Bridge: Connecting Cloud AI Agents to Local Tools via Browser Extensions
- Architecture
- How It Works
- Prerequisites
- Quick Start
- 1. Clone and install dependencies
- 2. Install the AgentCore CLI and deploy
- Replace the generated agent with ours
- Deploy to AWS
- 3. Configure the bridge with your runtime ARN
- 4. Load the extension in Chrome
- 5. Register the native messaging bridge
- 6. Restart Chrome and use it
- Project Structure
- Message Flow Detail
- Chat message (user → agent → response)
- MCP tool call (agent → extension → bridge → MCP server → back)
- Adding Your Own MCP Server
- Limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Clone and install dependencies

> git clone <this-repo> cd

### Architecture and design: Architecture

> ┌──────────────────────────── User's Machine ────────────────────────────┐

### Technology and requirements: Prerequisites

> Python 3.10+ Node.js 20+

### Limitations and security: Limitations

> This is a simplified

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 28,658 |
| JavaScript | 9,477 |
| Shell | 3,639 |
| CSS | 2,841 |
| HTML | 845 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/requirements.txt (capture: captured) — dependency clues: anyio, bedrock-agentcore, starlette, strands-agents, uvicorn
- bridge/requirements.txt (capture: captured) — dependency clues: anyio, bedrock-agentcore, boto3, fastmcp, mcp
- mcp-server/requirements.txt (capture: captured) — dependency clues: fastmcp, openpyxl

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-08-06T14:10:00Z
- Last pushed: 2026-08-05T22:36:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-bridge-agentcore)
- [README](https://github.com/aws-samples/sample-mcp-bridge-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-bridge-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-bridge-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
