# aws-samples/sample-serverless-ai-sandbox

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-ai-sandbox](https://github.com/aws-samples/sample-serverless-ai-sandbox)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-ai-sandbox/blob/main/README.md)
- README blob SHA: e45b136db9d10b8d86058e60ac164f5169807553
- README bytes captured: 38946
- README truncated at capture limit: False
- Repository ID: 1393419072
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-21T00:58:46+00:00

### Short excerpt (up to 300 words)

> 🎉 **New — Per-group **Cmd+K** command palette for uv sync --extra iac The architecture separates the **AWS account** with Lambda

### README headings

- AWS Serverless Agent Sandbox
- What is this?
- What can I do with this?
- Self-Hosted vs. Managed SaaS
- How it Works
- What runs inside each MicroVM
- Architecture
- Prerequisites
- Quick Start
- 1. Install dependencies
- 2. Build the MicroVM image
- 3. Build the proxy image
- 4. Deploy all stacks
- 5. Enable persistent storage (optional)
- 6. Verify your deployment
- Multi-tenancy
- How tenant resolution works
- Workspace isolation (S3 Files)
- Deploy
- Single-tenant (default): AWS_IAM auth, no authorizer
- Multi-tenant: Lambda authorizer with bearer tokens
- Demo tokens (multi-tenant only)
- Multi-tenant: bearer token (requires -c deploymentProfile=multi-tenant)
- Single-tenant (default): IAM auth
- Session limits
- For single-tenant operators
- Swapping for Cognito
- Per-Group Egress Policies
- Single-tenant (SigV4)
- Multi-tenant (Lambda authorizer / Cognito)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> 🎉 **New — Per-group

### Features and capabilities: Features

> **Cmd+K** command palette for

### Getting started and usage: 1. Install dependencies

> uv sync --extra iac

### Architecture and design: How it Works

> The architecture separates the

### Technology and requirements: Prerequisites

> **AWS account** with Lambda

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,635,265 |
| TypeScript | 498,480 |
| Dockerfile | 3,858 |
| JavaScript | 3,855 |
| Shell | 2,430 |
| CSS | 1,519 |
| Makefile | 974 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: agent-sandbox-sdk, aws-cdk-lib, boto3, cbor2, constructs, jsonschema, mcp, pyyaml, starlette, uvicorn, websockets
- console/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/credential-providers, @aws-sdk/signature-v4, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-select, @radix-ui/react-separator, @radix-ui/react-slot, @radix-ui/react-tabs, @radix-ui/react-tooltip, @smithy/hash-node, @smithy/protocol-http, @smithy/signature-v4, @tailwindcss/postcss, @types/node, @types/react, @types/react-dom, cbor-x, cborg
- egress/Dockerfile (capture: captured)
- protocol/codec/package.json (capture: captured)
- protocol/generators/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 2
- Last updated: 2026-12-17T05:44:24Z
- Last pushed: 2026-12-17T18:38:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-ai-sandbox)
- [README](https://github.com/aws-samples/sample-serverless-ai-sandbox/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-ai-sandbox/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-ai-sandbox/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
