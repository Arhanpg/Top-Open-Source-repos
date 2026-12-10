# aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent](https://github.com/aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent/blob/main/README.md)
- README blob SHA: fa06e2db84561121ddcbd58b4c68d83ea11a6da6
- README bytes captured: 10013
- README truncated at capture limit: False
- Repository ID: 1182889548
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:30:13+00:00

### Short excerpt (up to 300 words)

> The PR Review Agent 3. **pip** (comes with pip install -r requirements.txt bandit -r src/

### README headings

- PR Review Agent
- Overview
- Project Structure
- Prerequisites
- Required Tools
- AWS Setup
- Configure AWS credentials
- Set environment variables
- Verify Bedrock access
- Getting Started
- 1. Clone and Install
- Clone repository
- Create virtual environment
- Install dependencies
- Install pre-commit hooks
- 2. Configure Environment
- Copy environment template
- Edit .env with your values
- 3. Verify MCP Servers
- Test AWS Documentation MCP
- Test CDK MCP (if available)
- Test Well-Architected MCP (if available)
- Note: MCP servers are launched automatically by the agent when needed
- No manual installation required - uvx downloads and runs them on-demand
- 4. Run Tests
- Run unit tests
- Run with coverage
- Run integration tests (requires AWS credentials)
- Usage
- Docker (Quickest Way to Start)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The PR Review Agent

### Getting started and usage: Or on macOS: brew install uv

> 3. **pip** (comes with

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

### Limitations and security: Security scanning

> bandit -r src/

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 611,547 |
| Dockerfile | 1,028 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: GitPython, PyGithub, aiohttp, bedrock-agentcore, boto3, botocore, httpx, langchain-aws, langchain-core, langchain-mcp-adapters, langchain-openai, langgraph, langgraph-checkpoint-sqlite, mcp, openai, pydantic, pydantic-settings, python-dotenv, rich, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-03-16T17:27:21Z
- Last pushed: 2026-03-16T05:46:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent)
- [README](https://github.com/aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent/issues)
- [Releases](https://github.com/aws-samples/sample-nvidia-nemotron-3-super-pr-review-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
