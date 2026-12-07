# aws-samples/sample-agentcore-xrpl-guest-commerce

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-xrpl-guest-commerce](https://github.com/aws-samples/sample-agentcore-xrpl-guest-commerce)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-xrpl-guest-commerce/blob/main/README.md)
- README blob SHA: e152859a65fb92b48f3d43b87ff5c89713330c8a
- README bytes captured: 31801
- README truncated at capture limit: False
- Repository ID: 1449681317
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Non-production sample demonstrating agent-mediated guest media purchases with Amazon Bedrock AgentCore, x402 sandbox payments, and runtime-managed XRP settlement on XRPL.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:35:10+00:00

### Short excerpt (up to 300 words)

> bun install --frozen-lockfile bun flowchart LR Browser[React storefront] Common requirements: Bun 1.4.4 AWS access comes from

### README headings

- AgentCore XRPL Guest Commerce
- Add trailers and playback videos
- What works
- Architecture
- Payment behavior
- Session Inspector demo
- Ops Copilot demo
- Ledger Lodge hotel demo
- Validated Testnet flow
- Prerequisites
- Configure AWS access
- Install and test
- Configuration
- Local sandbox
- Bootstrap
- Deploy Runtime with sandbox payments
- Configure live XRP
- Configure AgentCore Payments with USDC
- Stack outputs
- Security boundaries
- Repository layout
- Remove the environment
- Official references

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install and test

> bun install --frozen-lockfile bun

### Architecture and design: Architecture

> flowchart LR Browser[React storefront]

### Technology and requirements: Prerequisites

> Common requirements: Bun 1.4.4

### Limitations and security: Security boundaries

> AWS access comes from

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 639,898 |
| CSS | 64,599 |
| JavaScript | 18,686 |
| Dockerfile | 1,814 |
| HTML | 1,327 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudfront, @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-secrets-manager, @aws-sdk/lib-dynamodb, @types/bun, @types/react, @types/react-dom, @x402/core, @x402/xrpl, aws-cdk, aws-cdk-lib, aws4fetch, buffer, cdk-nag, constructs, esbuild
- agent/Dockerfile (capture: captured)
- packages/agentcore-xrpl-settlement/package.json (capture: captured) — dependency clues: @x402/core, @x402/xrpl, xrpl
- packages/x402-payments/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore, @x402/core

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-07T19:41:05Z
- Last pushed: 2026-11-07T19:40:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-xrpl-guest-commerce)
- [README](https://github.com/aws-samples/sample-agentcore-xrpl-guest-commerce/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-xrpl-guest-commerce/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-xrpl-guest-commerce/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
