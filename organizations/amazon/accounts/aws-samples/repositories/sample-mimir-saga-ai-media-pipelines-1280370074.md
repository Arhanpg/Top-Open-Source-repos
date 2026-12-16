# aws-samples/sample-mimir-saga-ai-media-pipelines

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mimir-saga-ai-media-pipelines](https://github.com/aws-samples/sample-mimir-saga-ai-media-pipelines)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mimir-saga-ai-media-pipelines/blob/main/README.md)
- README blob SHA: 3c3aa829e1dfe8f80a21434035052862fad3fb81
- README bytes captured: 96487
- README truncated at capture limit: False
- Repository ID: 1280370074
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T05:20:25+00:00

### Short excerpt (up to 300 words)

> **Attributed per workflow**: Lambda, After deploying, run the Five CDK stacks deployed Node.js 22+ AWS CLI See CONTRIBUTING for more

### README headings

- Mimir & Saga AI Media Pipelines
- Table of Contents
- Architecture
- State Machines
- Summarizer Pipeline
- Chapterize Pipeline
- Live recordings: Summarize and Chapterize from MP4 windows
- Transcript-only Summarize and Chapterize
- Smart Reframe Pipeline
- Rough Cut Agent Pipeline
- Camera-Stability Analysis
- Mimir + Saga MCP Server
- Quick Start: Connect MCP Server to Quick Suite
- Quick Start: Connect MCP Server to Kiro
- Project Structure
- Prerequisites
- One-Click Deployment (CloudFormation + CodeBuild)
- Pipeline stack parameters
- Using existing secrets
- Local Deployment (for developers)
- Setup
- Deploy
- Terraform Deployment
- Configuration
- Agent Model
- Mimir Integrations (Auto-Registered)
- Mimir API key permissions
- Mimir custom action authentication
- Customer-owned S3 media
- Reframe: reading the original in place

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is and is not attributed

> **Attributed per workflow**: Lambda,

### Getting started and usage: Quick Start: Connect MCP Server to Quick Suite

> After deploying, run the

### Architecture and design: Architecture

> Five CDK stacks deployed

### Technology and requirements: Prerequisites

> Node.js 22+ AWS CLI

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 1,538,181 |
| Python | 673,559 |
| HCL | 408,685 |
| TypeScript | 246,641 |
| Shell | 67,466 |
| Dockerfile | 5,160 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-secrets-manager, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- agents/mimir-mcp-server/Dockerfile (capture: captured)
- agents/mimir-mcp-server/requirements.txt (capture: captured) — dependency clues: boto3, httpx, mcp
- agents/rough-cut-agent/Dockerfile (capture: captured)
- agents/rough-cut-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, requests, strands-agents, strands-agents-tools
- agents/xml-processor-agent/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-24T20:37:49Z
- Last pushed: 2026-12-11T22:50:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mimir-saga-ai-media-pipelines)
- [README](https://github.com/aws-samples/sample-mimir-saga-ai-media-pipelines/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mimir-saga-ai-media-pipelines/issues)
- [Releases](https://github.com/aws-samples/sample-mimir-saga-ai-media-pipelines/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
