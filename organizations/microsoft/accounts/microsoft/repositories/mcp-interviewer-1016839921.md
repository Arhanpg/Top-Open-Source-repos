# microsoft/mcp-interviewer

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mcp-interviewer](https://github.com/microsoft/mcp-interviewer)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mcp-interviewer/blob/main/README.md)
- README blob SHA: 3c61d0cc17bd873df30ffd4d52ca48d73710737c
- README bytes captured: 13242
- README truncated at capture limit: False
- Repository ID: 1016839921
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Catch MCP server issues before your agents do.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T09:11:17+00:00

### Short excerpt (up to 300 words)

> A Python CLI tool interviewer = MCPInterviewer(None, None) ⚠️ ***mcp-interviewer executes the MCP Interviewer was developed

### README headings

- Table of Contents
- How it works
- 🔎 Constraint checking
- 🛠️ Functional testing
- 🤖 LLM evaluation
- 📋 Report generation & CI integrations
- Installation
- As a CLI tool
- Via pip
- Or via uv
- Then,
- As a dependency
- Quick Start
- Command to run npx safely inside a Docker container
- Interview the MCP reference server
- Example
- Usage
- CLI
- Docker command to run uvx inside a container
- Basic constraint checking, server inspection, and report generation (no --model needed)
- Interview a server defined in VS Code or Claude Desktop mcp.json
- Add safe read-only functional testing with --test (requires --model)
- Add all LLM evaluation with --judge (requires --model and --test)
- Customize report sections and constraints, and emit SARIF 2.1.0 for CI / Code Scanning
- Test remote Streamable HTTP or SSE servers (including OAuth 2.1)
- Diff two interview JSON scorecards in CI and fail on breaking schema/annotation regressions
- Bring Your Own Models
- Python
- No client or model needed for basic functionality
- Any sync or async OpenAI Chat Completions client works

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> A Python CLI tool

### Features and capabilities: No client or model needed for basic functionality

> interviewer = MCPInterviewer(None, None)

### Getting started and usage: Quick Start

> ⚠️ ***mcp-interviewer executes the

### Limitations and security: Limitations

> MCP Interviewer was developed

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 428,308 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: httpx2, jsonschema, mcp, openai, tiktoken

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 158
- Forks at capture: 23
- Last updated: 2026-11-07T20:57:26Z
- Last pushed: 2026-12-03T03:10:55Z
- Topics: agentic-ai, evaluation, linter, llm, mcp

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mcp-interviewer)
- [README](https://github.com/microsoft/mcp-interviewer/blob/main/README.md)
- [Issues](https://github.com/microsoft/mcp-interviewer/issues)
- [Releases](https://github.com/microsoft/mcp-interviewer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
