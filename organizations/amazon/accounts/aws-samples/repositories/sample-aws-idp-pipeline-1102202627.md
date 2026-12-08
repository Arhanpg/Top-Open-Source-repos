# aws-samples/sample-aws-idp-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-idp-pipeline](https://github.com/aws-samples/sample-aws-idp-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-idp-pipeline/blob/main/README.md)
- README blob SHA: 86a13f0b65df11320197bbdf291f0831b28221ba
- README bytes captured: 18049
- README truncated at capture limit: False
- Repository ID: 1102202627
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

End-to-end Intelligent Document Processing (IDP) pipeline using Amazon Bedrock, LanceDB, Lambda, Strands Agents, and Step   Functions. Supports multimodal document analysis for PDFs, images, videos, and audio.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:44:48+00:00

### Short excerpt (up to 300 words)

> An AI-powered IDP prototype **Intelligent Document Processing (IDP)** pnpm install Node.js v18+ pnpm v8+

### README headings

- Overview
- Features
- Architecture
- CDK Stack Structure
- Core Workflows
- 1. Document Upload & Analysis Pipeline
- 2. Real-time Notifications (WebSocket)
- 3. AI Chat (Agent Core)
- 4. Backend API (HTTP)
- Key Design Decisions
- Getting Started
- Prerequisites
- Installation
- Clone the repository
- Install dependencies
- Set up environment variables
- Edit .env.local to configure your AWS profile and region
- Local Development
- Frontend dev server
- Run agent locally
- Deployment
- Deploy with mise (Recommended)
- Install mise (macOS)
- Deploy with stack selection (via fzf)
- Build all
- Direct CDK Deployment
- CDK bootstrap (first time only)
- Deploy all stacks
- Hotswap deploy (dev)
- Destroy resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> An AI-powered IDP prototype

### Features and capabilities: Features

> **Intelligent Document Processing (IDP)**

### Getting started and usage: Install dependencies

> pnpm install

### Technology and requirements: Prerequisites

> Node.js v18+ pnpm v8+

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,433,008 |
| Python | 1,203,179 |
| Rust | 89,177 |
| CSS | 81,207 |
| Shell | 14,682 |
| Dockerfile | 4,707 |
| JavaScript | 2,325 |
| HTML | 768 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @ark-ui/react, @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-elasticache-alpha, @aws-cdk/aws-lambda-python-alpha, @aws-crypto/sha256-browser, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-s3, @aws-sdk/client-ssm, @aws-sdk/credential-provider-cognito-identity, @aws-sdk/credential-providers, @aws-sdk/s3-request-presigner, @aws-sdk/signature-v4, @aws-sdk/util-format-url, @aws/nx-plugin, @base-ui/react, @eslint/js, @fortune-sheet/react, @hono/node-server, @hono/standard-validator, @hono/swagger-ui
- pyproject.toml (capture: captured) — dependency clues: boto3, fastapi, idp_v2.backend, idp_v2.idp_agent, lancedb, polars, pydantic, ruff, tantivy
- docs/package.json (capture: captured) — dependency clues: @astrojs/starlight, astro, astro-mermaid, highlight.js, marked, mermaid, sharp, unist-util-visit
- packages/backend/Dockerfile (capture: captured)
- packages/backend/pyproject.toml (capture: captured) — dependency clues: boto3, boto3-stubs, duckdb, fastapi, pydantic, pydantic-settings, sniffio, valkey-glide
- packages/frontend/package.json (capture: captured) — dependency clues: @codemirror/lang-sql, @types/d3-cloud, @types/d3-force, @uiw/react-codemirror, d3-cloud, d3-force, framer-motion

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 42
- Forks at capture: 21
- Last updated: 2026-11-23T06:38:48Z
- Last pushed: 2026-11-05T23:30:21Z
- Topics: agentcore, bedrock, idp, intelligent-document-processing, nova-sonic, strands, unstructured-data

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-idp-pipeline)
- [README](https://github.com/aws-samples/sample-aws-idp-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-idp-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-aws-idp-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
