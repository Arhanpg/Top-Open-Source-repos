# aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop](https://github.com/aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop/blob/main/README.md)
- README blob SHA: b6695010ddf42be43dad9d4ea69a5bc8cf0c8779
- README bytes captured: 7149
- README truncated at capture limit: False
- Repository ID: 1226705168
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A hands-on workshop for building a production multi-agent AI system on Amazon Bedrock AgentCore. An orchestrator agent coordinates three specialists — each built with a different framework (Strands, LangChain) and protocol (HTTP, A2A, MCP) — to diagnose, analyze, and fix data pipeline issues. Covers Runtime, Gateway, Memory, Policy, and Evaluations

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T19:00:52+00:00

### Short excerpt (up to 300 words)

> Each specialist agent runs Python 3.11+ AWS account

### README headings

- AgentCore Multi-Agent Workshop: Data Pipeline Ops
- The Story
- What You'll Learn
- Architecture
- Repository Structure
- Prerequisites
- Quick Start
- Clone the repo
- 👉 Start Here
- Frameworks Used
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Each specialist agent runs

### Technology and requirements: Prerequisites

> Python 3.11+ AWS account

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 31,458 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agents/data-quality-langchain/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, httpx, langchain, langchain-aws, langchain-community, langchain-mcp-adapters, langgraph, mcp, opentelemetry-instrumentation-langchain, python-dotenv
- agents/data-quality-langchain/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, httpx, langchain, langchain-aws, langchain-community, langchain-mcp-adapters, langgraph, mcp, opentelemetry-instrumentation-langchain, python-dotenv
- agents/orchestrator-strands/pyproject.toml (capture: captured) — dependency clues: a2a-sdk, aws-opentelemetry-distro, bedrock-agentcore, httpx, python-dotenv, strands-agents, strands-agents-tools
- agents/orchestrator-strands/requirements.txt (capture: captured) — dependency clues: a2a-sdk, aws-opentelemetry-distro, bedrock-agentcore, httpx, python-dotenv, strands-agents, strands-agents-tools
- agents/pipeline-monitor-langchain/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, httpx, langchain, langchain-aws, langchain-community, langchain-mcp-adapters, langgraph, mcp, opentelemetry-instrumentation-langchain, python-dotenv
- agents/pipeline-monitor-langchain/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, httpx, langchain, langchain-aws, langchain-community, langchain-mcp-adapters, langgraph, mcp, opentelemetry-instrumentation-langchain, python-dotenv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 8
- Forks at capture: 0
- Last updated: 2026-12-04T18:52:37Z
- Last pushed: 2026-07-28T13:40:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop)
- [README](https://github.com/aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-framework-protocol-agentcore-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
