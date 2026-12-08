# aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account/blob/main/README.md)
- README blob SHA: 494a949e6f16319a1d675c7101569746e6c2180b
- README bytes captured: 25252
- README truncated at capture limit: False
- Repository ID: 1311094299
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:33:52+00:00

### Short excerpt (up to 300 words)

> Cross-account tool federation using git clone https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account.git cd **One agent, three LOB **4 AWS accounts** (1 This sample is an

### README headings

- 🏦 Multi-Account Banking Agent — Centralized Agent, Distributed MCP Servers
- Overview
- Security Model and Scope
- Architecture
- Getting Started
- Prerequisites
- Okta Setup (One-Time)
- Account Setup
- ~/.aws/config — each profile maps to one of your 4 accounts.
- NOTE: the account IDs below are informational only, NOT config keys.
- Each profile's account is determined by its credentials (set via
- `aws configure` above); deploy.sh auto-detects the IDs via
- `aws sts get-caller-identity`.
- account: 111111111111  ← your shared-services account
- account: 222222222222  ← any account for retail banking LOB
- account: 333333333333  ← any account for transaction banking LOB
- account: 444444444444  ← any account for lending & wealth LOB
- Deployment
- Deploy Options
- Post-Deploy: Okta Redirect URIs (one-time)
- Demo Scenarios
- Cleanup
- Components & Data Flow
- Components
- Data Flow (per user question)
- Cross-Account Auth Chain
- Key Design Decisions
- Production Considerations
- Project Structure
- References

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Cross-account tool federation using

### Getting started and usage: Getting Started

> git clone https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account.git cd

### Architecture and design: Architecture

> **One agent, three LOB

### Technology and requirements: Prerequisites

> **4 AWS accounts** (1

### Limitations and security: Security Model and Scope

> This sample is an

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 139,554 |
| Shell | 38,183 |
| JavaScript | 21,003 |
| CSS | 8,582 |
| HTML | 1,721 |
| Dockerfile | 1,414 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/lob/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- infra/platform/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- platform-account/agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, mcp, strands-agents, strands-agents-builder
- lob-accounts/lending-wealth/mcp_server/Dockerfile (capture: captured)
- lob-accounts/lending-wealth/mcp_server/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, mcp
- lob-accounts/retail-banking/mcp_server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-10-23T14:13:14Z
- Last pushed: 2026-11-15T14:38:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account)
- [README](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-bedrock-agentcore-banking-mcp-multi-account/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
