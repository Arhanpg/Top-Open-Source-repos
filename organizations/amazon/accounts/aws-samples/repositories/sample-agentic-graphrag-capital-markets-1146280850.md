# aws-samples/sample-agentic-graphrag-capital-markets

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-graphrag-capital-markets](https://github.com/aws-samples/sample-agentic-graphrag-capital-markets)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-graphrag-capital-markets/blob/main/README.md)
- README blob SHA: 3178d0690c24d6fb28fcfe398ce25674f1784441
- README bytes captured: 13782
- README truncated at capture limit: False
- Repository ID: 1146280850
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:17:22+00:00

### Short excerpt (up to 300 words)

> This demo showcases a cd tenkAnalyzerAgent/cdk npm install *Financial analysis agent combining **AWS Account** with Bedrock **Demo-grade deployment characteristics:** TigerGraph

### README headings

- Agentic GraphRAG for Capital Markets
- Overview
- Disclaimer
- Architecture
- Security Notes
- Prerequisites
- Quick Start
- Part 1: Prepare Data & Docker Image (10 minutes)
- 1.1 Download TigerGraph Docker Image
- 1.2 Prepare Graph Data
- Update base_path in the script to point to your downloaded data
- Part 2: Deploy AWS Infrastructure (10 minutes)
- 2.1 Install CDK Dependencies
- 2.2 Deploy CDK Stacks
- Synthesize to verify no errors
- Deploy Docker image first
- Deploy main stack (no context variables needed!)
- Part 3: Set Up TigerGraph on EC2 (15 minutes)
- 3.1 Upload TigerGraph Docker Image and Data to S3
- Upload TigerGraph docker image
- Your docker image file name may differ. Modify the command to match the file you downloaded.
- Upload prepared data
- 3.2 Connect to EC2 via SSM
- 3.3 Set Up TigerGraph on EC2
- Change to home directory (SSM starts in /usr/bin)
- Update system and install Docker
- Download files from S3
- Load and run TigerGraph
- Start TigerGraph container
- Wait ~30 seconds for TigerGraph to initialize, then enter container

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This demo showcases a

### Getting started and usage: 2.1 Install CDK Dependencies

> cd tenkAnalyzerAgent/cdk npm install

### Architecture and design: Architecture

> *Financial analysis agent combining

### Technology and requirements: Prerequisites

> **AWS Account** with Bedrock

### Limitations and security: Security Notes

> **Demo-grade deployment characteristics:** TigerGraph

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 41,520 |
| TypeScript | 33,967 |
| Jupyter Notebook | 14,746 |
| JavaScript | 1,080 |
| Dockerfile | 756 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- tenkAnalyzerAgent/Dockerfile (capture: captured)
- tenkAnalyzerAgent/pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, mcp, pytest, pytest-asyncio, pytigergraph, requests, strands-agents, strands-agents-tools
- tenkAnalyzerAgent/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 1
- Last updated: 2026-07-31T13:48:14Z
- Last pushed: 2026-05-11T16:54:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-graphrag-capital-markets)
- [README](https://github.com/aws-samples/sample-agentic-graphrag-capital-markets/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-graphrag-capital-markets/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-graphrag-capital-markets/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
