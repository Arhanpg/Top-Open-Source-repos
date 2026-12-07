# aws-samples/sample-agentcore-s3-files

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-s3-files](https://github.com/aws-samples/sample-agentcore-s3-files)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-s3-files/blob/main/README.md)
- README blob SHA: 272f6f64cc9669eab8bd5ceff8b22b545777c938
- README bytes captured: 24838
- README truncated at capture limit: False
- Repository ID: 1451656693
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:29:34+00:00

### Short excerpt (up to 300 words)

> When building multi-agent AI Configuration is driven by Agents never touch the Amazon Bedrock AgentCore Runtime This sample applies least-privilege

### README headings

- Shared Persistent Storage for Multi-Agent AI Workflows
- Amazon Bedrock AgentCore Runtime + Amazon S3 Files
- Table of contents
- Intent
- Motivation
- Applicability
- Architecture
- S3 folder structure
- Key design decisions
- The workflow: end-to-end review (analyzer → reviewer)
- Repository layout
- Prerequisites
- Quick start
- ── Initialise Terraform (downloads the aws / null / external providers) ──
- -upgrade reconciles provider versions with providers.tf; run once per checkout
- and whenever provider constraints change.
- Edit the copied file (region + naming); account = your AWS_PROFILE
- Format + validate before planning
- ── Phase 1: VPC + security group + ECR repos + S3 Files (bucket/fs/access point) + IAM ──
- config.yaml: vpc.create_vpc: true, agentcore.create_runtimes: false
- Always plan to a file, review it, then apply exactly that plan.
- ── Build & push all 4 images to the Phase-1 ECR repos ──
- Reads ecr_repository_urls from terraform output, logs in, builds each Dockerfile
- and pushes it. Region/tag/platform are overridable via env (defaults shown).
- ./scripts/build_and_push.sh analyzer-agent  # or a subset
- No config edit needed — each runtime's image defaults to its derived ECR repo
- (<project>-<env>-<key>-agent / -mcp) at agentcore.image_tag. Override only via an
- optional container_uri in config.yaml if you push somewhere else.
- ── Phase 2: the AgentCore runtimes (MCP servers + agents) ──
- flip config.yaml: agentcore.create_runtimes: true   (images come from the Phase-1 ECR repos)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Motivation

> When building multi-agent AI

### Getting started and usage: Quick start

> Configuration is driven by

### Architecture and design: Architecture

> Agents never touch the

### Technology and requirements: Prerequisites

> Amazon Bedrock AgentCore Runtime

### Limitations and security: Security

> This sample applies least-privilege

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 99,980 |
| Python | 89,842 |
| Shell | 25,343 |
| Dockerfile | 10,016 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- scripts/requirements.txt (capture: captured) — dependency clues: boto3, httpx
- src/shared/pyproject.toml (capture: captured) — dependency clues: boto3, httpx, mcp, strands-agents, structlog
- src/agents/analyzer/Dockerfile (capture: captured)
- src/agents/analyzer/pyproject.toml (capture: captured) — dependency clues: a2a-sdk, aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, httpx, mcp, strands-agents, structlog, uvicorn
- src/agents/reviewer/Dockerfile (capture: captured)
- src/agents/reviewer/pyproject.toml (capture: captured) — dependency clues: a2a-sdk, aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, httpx, mcp, strands-agents, structlog, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-18T09:10:59Z
- Last pushed: 2026-11-09T17:36:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-s3-files)
- [README](https://github.com/aws-samples/sample-agentcore-s3-files/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-s3-files/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-s3-files/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
