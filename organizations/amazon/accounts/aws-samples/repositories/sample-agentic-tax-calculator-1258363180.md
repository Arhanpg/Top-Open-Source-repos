# aws-samples/sample-agentic-tax-calculator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-tax-calculator](https://github.com/aws-samples/sample-agentic-tax-calculator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-tax-calculator/blob/main/README.md)
- README blob SHA: 5252dae3038b3ce96e6bcf0a1c91d75ef30b3b10
- README bytes captured: 17926
- README truncated at capture limit: False
- Repository ID: 1258363180
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-agent AI starter kit for deterministic tax computation using Amazon Bedrock AgentCore, LangGraph, and MCP

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:35:58+00:00

### Short excerpt (up to 300 words)

> A configurable reference implementation cd agentic-tax-calculator pip install flowchart TB subgraph Client["AI **Python 3.11+** **Node.js 18+** This application processes sensitive

### README headings

- Agentic Tax Calculator
- Overview
- Prerequisites
- Installation
- Clone and install
- Running with Mock Data
- Option 1: Interactive demo UI (recommended for first look)
- Option 2: Run the MCP server directly
- Option 3: Run via the unified entry point
- Option 4: Run a quick tax calculation via CLI
- Run Tests
- Configuration
- Switching to Real Services
- Point to your GraphQL API
- Configure Okta auth
- Running with the Local GraphQL Server (Integration Testing)
- Terminal 1: Start the local GraphQL server
- Server at http://localhost:8090/graphql
- GraphiQL playground available in browser at same URL
- Terminal 2: Run integration tests
- Terminal 2 (alternative): Run the MCP server in GraphQL mode
- AgentCore Deployment
- 1. Install AgentCore CLI
- 2. Create the AgentCore project
- 3. Deploy supporting infrastructure (DynamoDB + IAM)
- 4. Add gateway with Okta JWT auth
- 5. Add memory with strategies
- 6. Deploy to AgentCore
- Kubernetes Deployment
- Local Development with Docker Compose

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> A configurable reference implementation

### Getting started and usage: Clone and install

> cd agentic-tax-calculator pip install

### Architecture and design: Architecture

> flowchart TB subgraph Client["AI

### Technology and requirements: Prerequisites

> **Python 3.11+** **Node.js 18+**

### Limitations and security: Security

> This application processes sensitive

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 232,348 |
| Dockerfile | 581 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, httpx, hypothesis, langgraph, mcp, pydantic, pydantic-settings, pytest, pytest-asyncio, strawberry-graphql, streamlit, uvicorn
- requirements.txt (capture: captured) — dependency clues: boto3, httpx, langgraph, mcp, opentelemetry-api, opentelemetry-instrumentation, opentelemetry-sdk, pydantic, pydantic-settings
- langgraph-studio/pyproject.toml (capture: captured) — dependency clues: boto3, langchain-aws, langgraph, langgraph-cli, pydantic
- infra/helm/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-08T15:39:52Z
- Last pushed: 2026-06-08T15:38:54Z
- Topics: agentcore, aws, bedrock, generative-ai, langgraph, mcp, multi-agent, python, sample

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-tax-calculator)
- [README](https://github.com/aws-samples/sample-agentic-tax-calculator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-tax-calculator/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-tax-calculator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
