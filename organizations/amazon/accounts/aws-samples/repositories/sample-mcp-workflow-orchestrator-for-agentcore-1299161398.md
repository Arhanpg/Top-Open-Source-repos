# aws-samples/sample-mcp-workflow-orchestrator-for-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-workflow-orchestrator-for-agentcore](https://github.com/aws-samples/sample-mcp-workflow-orchestrator-for-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-workflow-orchestrator-for-agentcore/blob/main/README.md)
- README blob SHA: ad4abf5e9ce7d739f48a07928bbf7ef565856a12
- README bytes captured: 15049
- README truncated at capture limit: False
- Repository ID: 1299161398
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reference architecture for building multi-MCP-server systems on Amazon Bedrock AgentCore — explainable planner, pluggable YAML registry, cross-server evidence correlation. Swap in any MCP servers; the orchestration pattern stays the same.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:20:03+00:00

### Short excerpt (up to 300 words)

> You: "Someone changed IAM python -m venv .venv Your machine (CLI) │ Python 3.11+ AWS CLI

### README headings

- AWS MCP Workflow Orchestrator
- When to Use This
- When NOT to Use This
- Why This Exists
- What It Does
- Key Features
- Architecture
- Quickstart
- Prerequisites
- Deploy
- Confirm you are using the intended sandbox account
- Deploy all infrastructure (Lambda, ECR, Gateway, IAM roles).
- The script refuses to run if the account ID does not match.
- Copy the output into .env
- Edit .env with the AGENTCORE_GATEWAY_URL from deploy output
- Install & Run
- Run the orchestrator
- Test All Tools
- Tear Down
- Adding a New MCP Server
- Step 1: Create a YAML manifest
- mcp_registry/s3.yaml
- Step 2: Create a Dockerfile
- lambda/Dockerfile.s3
- Step 3: Add to the deploy script
- Step 4: Validate the Integration
- Repository Layout
- How It Works
- Limitations
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> You: "Someone changed IAM

### Getting started and usage: Install & Run

> python -m venv .venv

### Architecture and design: Architecture

> Your machine (CLI) │

### Technology and requirements: Prerequisites

> Python 3.11+ AWS CLI

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 50,412 |
| Shell | 21,723 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, mcp, pydantic, pytest, pytest-asyncio, pyyaml, rich, ruff

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-11-11T03:04:55Z
- Last pushed: 2026-10-23T08:05:04Z
- Topics: agentcore, agentcore-gateway, ai-agents, aws, bedrock, explainability, mcp, model-context-protocol, multi-servers, orchestration, reference-architecture

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-workflow-orchestrator-for-agentcore)
- [README](https://github.com/aws-samples/sample-mcp-workflow-orchestrator-for-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-workflow-orchestrator-for-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-workflow-orchestrator-for-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
