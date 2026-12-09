# microsoft/thinkingbox

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/thinkingbox](https://github.com/microsoft/thinkingbox)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/thinkingbox/blob/main/README.md)
- README blob SHA: fc3c2aeca1eb3e2046660c90b4bfac651c292e77
- README bytes captured: 21431
- README truncated at capture limit: False
- Repository ID: 1218324447
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

thinkingbox is a framework for defining tool as MCP servers, running LLM agents against them, and evaluating agent behavior — for offline training-data generation, reinforcement-learning training loops, and model evaluation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:05:48+00:00

### Short excerpt (up to 300 words)

> ThinkingBox is a framework uv venv --python 3.12 This section describes the uv venv --python 3.12

### README headings

- ThinkingBox
- Introduction
- Repositories
- Setup
- Clone
- OR using GitHub CLI
- Development Setup
- Install thinkingbox in editable mode with dev dependencies
- (for contributors) Install pre-commit hooks
- Pre-commit hooks
- run pre-commit hooks once on modified files
- run pre-commit hooks once on all files
- CLI overview
- Verify install
- ThinkingBox unit tests
- run the session proxy with the test MCP servers configuration
- run the tests
- Architecture
- MCP Session Proxy
- Auto-discover the bundled servers under thinkingbox/tools/mcp_*.py
- (only mcp_cloud_drive — useful for the smoke test, nothing else)
- Real workloads: point at thinkingbox-data's master servers config
- Data flow: a single tool call
- LLM Configuration
- Interactive TUI
- run a test from file
- or if chatting with a test case (--name), execute its associated test
- show tool definition
- show conversation in raw format
- get effects/state from the server

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> ThinkingBox is a framework

### Getting started and usage: Install thinkingbox in editable mode with dev dependencies

> uv venv --python 3.12

### Architecture and design: Architecture

> This section describes the

### Technology and requirements: Install thinkingbox in editable mode with dev dependencies

> uv venv --python 3.12

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 845,089 |
| Shell | 8,405 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: azure-identity, black, click, fastmcp, flake8, httpx, isort, mcp, numpy, pre-commit, prompt_toolkit, pydantic, pytest, pytest-asyncio, python-dateutil, pyyaml, requests, rich, scipy, starlette

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 125
- Forks at capture: 15
- Last updated: 2026-12-04T09:15:32Z
- Last pushed: 2026-10-15T20:22:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/thinkingbox)
- [README](https://github.com/microsoft/thinkingbox/blob/main/README.md)
- [Issues](https://github.com/microsoft/thinkingbox/issues)
- [Releases](https://github.com/microsoft/thinkingbox/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
