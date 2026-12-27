# aws-samples/sample-autonomous-agents-at-scale

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-autonomous-agents-at-scale](https://github.com/aws-samples/sample-autonomous-agents-at-scale)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-autonomous-agents-at-scale/blob/main/README.md)
- README blob SHA: f8532b6583a3c307201d387033467bf0e709e82f
- README bytes captured: 28794
- README truncated at capture limit: False
- Repository ID: 1506187524
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A governed, cost-optimized operating model for autonomous agents on Amazon Bedrock AgentCore: runtime capability discovery from the AWS Agent Registry and per-capability model selection.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T19:50:02+00:00

### Short excerpt (up to 300 words)

> An autonomous agent that **Architecture flow:** 1. **User **Python 3.11 or later**, **What enforces the agent's

### README headings

- Autonomous Agents at Scale
- Table of Contents
- Overview
- Architecture
- Core concepts
- Skill or agent?
- A skill runs outside the orchestrator
- Runtime platform version
- Cost
- Prerequisites
- Deployment Steps
- Deployment Validation
- 1. Tool infrastructure: two gateways, two Lambdas, three roles
- 2. Three runtimes READY (orchestrator plus the two A2A specialists)
- 3. Catalog records APPROVED: 2 MCP, 2 AGENT, 3 SKILL
- Running the sample
- Measuring a session
- Security
- Responsible AI considerations
- Next Steps
- Cleanup
- FAQ, Known Issues, and Limitations
- Known issues and limitations
- Notices
- Authors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> An autonomous agent that

### Architecture and design: Architecture

> **Architecture flow:** 1. **User

### Technology and requirements: Prerequisites

> **Python 3.11 or later**,

### Limitations and security: Security

> **What enforces the agent's

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 191,566 |
| HTML | 16,317 |
| Shell | 11,653 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- frontend/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, uvicorn
- agents/cost-estimator/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, strands-agents
- agents/orchestrator/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, mcp, mcp-proxy-for-aws, strands-agents
- agents/well-architected-reviewer/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-12-24T12:50:39Z
- Last pushed: 2026-12-21T21:54:25Z
- Topics: a2a, agentcore, agentregistry, ai-agents, amazon-bedrock, aws-samples, mcp, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-autonomous-agents-at-scale)
- [README](https://github.com/aws-samples/sample-autonomous-agents-at-scale/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-autonomous-agents-at-scale/issues)
- [Releases](https://github.com/aws-samples/sample-autonomous-agents-at-scale/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
