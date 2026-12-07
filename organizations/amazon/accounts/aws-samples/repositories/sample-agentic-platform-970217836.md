# aws-samples/sample-agentic-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-platform](https://github.com/aws-samples/sample-agentic-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-platform/blob/main/README.md)
- README blob SHA: 820ef09099d3f064c962152c3976d25bc12b83b6
- README bytes captured: 9386
- README truncated at capture limit: False
- Repository ID: 970217836
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample agentic ai platform to run agentic workflows on AWS using either EKS or Bedrock AgentCore with open source frameworks like LangChain/LangGraph, Strands, etc..  

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:25:47+00:00

### Short excerpt (up to 300 words)

> Prerequisites: Python 3.12, uv, The platform is organized Run security scans before

### README headings

- Agentic Platform
- Project Status
- Architecture at a Glance
- Infrastructure Stacks
- Choosing a Compute Layer
- Lifecycle Separation
- Architecture Diagrams
- EKS-Based Architecture
- Agent Process Architecture
- AgentCore Architecture
- Repository Layout
- Agents
- Labs
- Getting Started
- Local Development Quickstart
- Clone and install
- Start supporting services (Postgres, Redis, LiteLLM, Memory Gateway)
- Run an agent
- Run an MCP server
- Stop supporting services when done
- Deploying to AWS
- Security
- Contributing
- Authors
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Local Development Quickstart

> Prerequisites: Python 3.12, uv,

### Architecture and design: Architecture at a Glance

> The platform is organized

### Limitations and security: Security

> Run security scans before

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 703,181 |
| Jupyter Notebook | 523,147 |
| HCL | 303,560 |
| Shell | 26,282 |
| Dockerfile | 10,948 |
| Makefile | 5,573 |
| Go Template | 2,428 |
| Mako | 689 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: alembic, bedrock-agentcore, boto3, chromadb, cryptography, fastapi, ipython, jupyter, labs-common, langchain-aws, langchain-core, langchain-litellm, langchain-mcp-adapters, langgraph, litellm, llama-index, mcp, nest-asyncio, nova-act, opentelemetry-api
- labs/pyproject.toml (capture: captured)
- k8s/helm/charts/agentic-service/Chart.yaml (capture: captured)
- k8s/helm/charts/litellm/Chart.yaml (capture: captured)
- k8s/helm/charts/mcp-server/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 157
- Forks at capture: 63
- Last updated: 2026-11-27T06:52:32Z
- Last pushed: 2026-11-04T20:09:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-platform)
- [README](https://github.com/aws-samples/sample-agentic-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-platform/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
