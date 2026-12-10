# aws-samples/sample-observability-agent-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-observability-agent-bedrock-agentcore](https://github.com/aws-samples/sample-observability-agent-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-observability-agent-bedrock-agentcore/blob/main/README.md)
- README blob SHA: f7534f084c3bf1c8737731628c228cc6dc18ea36
- README bytes captured: 10740
- README truncated at capture limit: False
- Repository ID: 1159064489
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An AI-powered observability agent that helps Site Reliability Engineers (SREs) investigate incidents and MTTR.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:31:49+00:00

### Short excerpt (up to 300 words)

> Best for: Learning, POC, The agent queries three AWS account with appropriate This sample follows AWS

### README headings

- Observability Agent with Amazon Bedrock AgentCore
- Architecture
- Choose Your Path
- Option A: Quick Start (Build from Scratch)
- Option B: Integrate with Existing Infrastructure
- Quick Start (Build from Scratch)
- Prerequisites
- Step 1: Clone and Setup
- Step 2: Create OpenSearch Serverless Collection
- Set your AWS account ID
- Create encryption policy
- Create network policy
- Create data access policy
- Create collection
- Step 3: Configure Environment
- Get collection endpoint
- Step 4: Generate Test Data
- Step 5: Deploy the Agent
- Step 6: Grant Permissions
- Replace with your actual role name from deploy output
- Add OpenSearch permissions
- Update OpenSearch data access policy
- Step 7: Test the Agent
- Wait for IAM propagation
- Health check — uses get_red_metrics to show Rate/Error/Duration per service
- Error investigation — uses search_logs + get_red_metrics to find errors
- Service deep dive — uses get_spans + search_logs to trace failures
- Trace correlation — uses get_spans + search_logs to follow a request across services
- Metrics query — uses query_metrics to check infrastructure health
- Root cause analysis — agent combines all tools to investigate

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Option A: Quick Start (Build from Scratch)

> Best for: Learning, POC,

### Architecture and design: Architecture

> The agent queries three

### Technology and requirements: Prerequisites

> AWS account with appropriate

### Limitations and security: Security

> This sample follows AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 36,397 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, black, mcp, opensearch-py, pydantic, pytest, requests, ruff, strands-agents, strands-agents-tools
- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, opensearch-py, requests, requests-aws4auth, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-10-22T13:24:44Z
- Last pushed: 2026-02-16T10:08:12Z
- Topics: agentcore, agentic-ai, aws, observability-data, opensearch, prometheus, sre, strands-agent

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-observability-agent-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-observability-agent-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-observability-agent-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-observability-agent-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
