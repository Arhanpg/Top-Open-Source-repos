# aws-samples/sample-semantic-layer-structured

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-semantic-layer-structured](https://github.com/aws-samples/sample-semantic-layer-structured)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-semantic-layer-structured/blob/main/README.md)
- README blob SHA: b0206c1649690a54c76c19821f5839d99d27fe21
- README bytes captured: 155271
- README truncated at capture limit: False
- Repository ID: 1198881297
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:16:25+00:00

### Short excerpt (up to 300 words)

> This sample architecture illustrates This split is what 17 stacks deploy unconditionally; 1. **AWS Account** with **Authentication**: Amazon Cognito (OAuth

### README headings

- Sample Semantic Layer for Structured Data
- Overview
- Key Capabilities
- Demo
- Virtual Knowledge Graph Flow
- Semantic RAG Flow
- Architecture
- Technology Stack
- Frontend
- Backend & Infrastructure
- Data & Knowledge Layer
- Security & Observability
- User Stories & Features
- Admin Flow
- 1. Describe Application Intent
- 2. Select Data Sources
- 3. Review Metadata
- 4. Select Semantic Layer Type ^1
- 5a. Build Knowledge Graph (VKG **and Hybrid** paths) ^1
- 5b. Build Semantic Metadata (Semantic RAG path)
- 6. View Results & Manage the Layer
- End User Flow (Querying)
- Conversational Chat (multi-turn)
- Data Sources
- 1. DynamoDB - Operational Data (12 tables)
- 2. S3 Tables (Apache Iceberg) - Analytical Data
- AI Agents (Strands Framework)
- 1. Ontology Generation Agent (VKG)
- 2. Metadata Generation Agent (Semantic RAG)
- Incremental (delta) builds

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This sample architecture illustrates

### Getting started and usage: Install vs enforce — three independent switches

> This split is what

### Architecture and design: Stack Architecture (up to 21 stacks)

> 17 stacks deploy unconditionally;

### Technology and requirements: Prerequisites

> 1. **AWS Account** with

### Limitations and security: Security & Observability

> **Authentication**: Amazon Cognito (OAuth

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 5,631,802 |
| TypeScript | 822,607 |
| JavaScript | 708,529 |
| Java | 178,052 |
| Shell | 30,256 |
| Dockerfile | 7,086 |
| CSS | 2,220 |
| HTML | 636 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- agents/requirements.txt (capture: captured) — dependency clues: PyJWT, aiohttp, aws-opentelemetry-distro, bedrock-agentcore, boto3, botocore, cryptography, mcp-proxy-for-aws, networkx, openinference-instrumentation-strands-agents, opentelemetry-exporter-otlp-proto-http, opentelemetry-sdk, pydantic, pyiceberg, pyshacl, python-dotenv, rdflib, requests, sqlglot, strands-agents
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-sdk/client-athena, @aws-sdk/client-codebuild, @aws-sdk/client-lambda, @aws-sdk/client-secrets-manager, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, jest, ts-jest, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @cloudscape-design/components, @cloudscape-design/global-styles, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, aws-amplify, axios, react, react-dom, react-force-graph-2d, react-markdown, react-router-dom, react-scripts, recharts, remark-gfm, socket.io-client
- lambda/dlq-processor/Dockerfile (capture: captured)
- lambda/dlq-processor/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 3
- Last updated: 2026-10-21T07:47:26Z
- Last pushed: 2026-11-17T16:40:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-semantic-layer-structured)
- [README](https://github.com/aws-samples/sample-semantic-layer-structured/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-semantic-layer-structured/issues)
- [Releases](https://github.com/aws-samples/sample-semantic-layer-structured/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
