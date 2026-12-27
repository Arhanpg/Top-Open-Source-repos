# aws-samples/sample-agentcore-enterprise-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-enterprise-platform](https://github.com/aws-samples/sample-agentcore-enterprise-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-enterprise-platform/blob/main/README.md)
- README blob SHA: 38f903db32e563f7c8c34153890310c465382161
- README bytes captured: 26535
- README truncated at capture limit: False
- Repository ID: 1330929050
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Amazon Bedrock AgentCore enterprise platform accelerator with AWS CDK, Terraform organization guardrails, MCP/A2A agents, security, memory, and observability.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T10:59:37+00:00

### Short excerpt (up to 300 words)

> python scripts/invoke.py "Hello! What python3.13 -m venv .venv Want the full picture? Before you deploy: **AWS

### README headings

- Enterprise Agentic AI Platform Accelerator
- What You Get
- How to use this accelerator
- Choose Your Starting Point
- Getting Started
- Prerequisites
- Architecture
- Design
- Install dependencies once
- Pick a profile: writes platform.yaml, validates it, prints the stacks it produces
- Other profiles: migration | multi-agent | platform-team | security-focused | production
- Or compose the axes (posture wins for security:, journey owns agents:):
- ./scripts/deploy.sh design --journey migration --topology federated --posture hardened
- Edit platform.yaml (accounts, IdP and identity.mode, framework, controls...)
- and re-run `design` to re-validate. Every key: docs/PLATFORM_YAML.md
- Read-only check of tools, AWS target, secrets, model, and migration inputs
- Add your use case to the design (scaffolds use-cases/<name>/ and enables it)
- Build
- Build the platform and the use cases in the design
- Build a smaller scope instead
- Build a design in CI/CD
- Use the guided run for explanations and checks after each module
- The script needs bash 4.4 or newer. macOS includes bash 3.2.
- Install a newer version with `brew install bash`, then run `bash scripts/deploy.sh ...`.
- Verify
- AWS_REGION is optional: the tools read the region you deployed with
- (platform.yaml or workshop.env). Set it only to override.
- Health check: runs every check your configuration promises (gateway, memory,
- observability, live agent invokes, ...) and exits non-zero on any failure.
- Invoke the deployed agent. Add --session <id> to continue a conversation.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Ask it about its role, not its tools.)

> python scripts/invoke.py "Hello! What

### Getting started and usage: Install dependencies once

> python3.13 -m venv .venv

### Architecture and design: Architecture

> Want the full picture?

### Technology and requirements: Prerequisites

> Before you deploy: **AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,570,247 |
| Shell | 199,942 |
| HTML | 57,436 |
| JavaScript | 43,769 |
| CSS | 36,876 |
| HCL | 16,333 |
| Dockerfile | 15,081 |
| Makefile | 2,317 |
| Cedar | 1,182 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, botocore, colorama, constructs, cryptography, pydantic, pytest, pyyaml, requests
- dashboard/package.json (capture: captured)
- agent-code/agui-langgraph-agent/Dockerfile (capture: captured)
- agent-code/agui-langgraph-agent/requirements.txt (capture: captured) — dependency clues: PyJWT, bedrock-agentcore, copilotkit, langchain, langchain-aws, langchain-mcp-adapters, langgraph, langgraph-checkpoint-aws, langgraph-prebuilt, mcp
- agent-code/agui-strands-agent/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 29
- Forks at capture: 14
- Last updated: 2026-12-26T08:04:25Z
- Last pushed: 2026-12-23T15:03:41Z
- Topics: a2a-protocol, agentcore, agentcore-agent, agentcore-gateway, agentcore-identity, agentcore-runtime, agentic-ai, agentic-ai-architecture, agentic-ai-platform, ai, amazon-bedrock-agentcore, claude, enterprise-ai, generative-ai, langgraph, mcp, multi-agent-systems, observability, security, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-enterprise-platform)
- [README](https://github.com/aws-samples/sample-agentcore-enterprise-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-enterprise-platform/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-enterprise-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
