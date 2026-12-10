# aws-samples/sample-semantic-lakehouse

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-semantic-lakehouse](https://github.com/aws-samples/sample-semantic-lakehouse)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-semantic-lakehouse/blob/main/README.md)
- README blob SHA: a2e7cf1757fe52bbb28b513348677ef87e5b6c07
- README bytes captured: 58649
- README truncated at capture limit: False
- Repository ID: 1218685166
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Demo of a semantic lakehouse on AWS using Agentcore and Iceberg

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:16:01+00:00

### Short excerpt (up to 300 words)

> **Interactive Ontology Graph** — uv sync --extra test ┌─────────────────────────────────────────────────────────────┐ │ Frontend (CloudFront Python 3.10+ uv (Python

### README headings

- Semantic Lakehouse Demo
- Key Features
- Table of Contents
- Architecture
- Auth Chain
- Components
- Data Layer
- API Service (`api/`)
- AI Agents (`agents/`)
- MCP Servers (behind AgentCore Gateway)
- Frontend (`frontend/`)
- Infrastructure (`infra/`)
- Data Generation (`scripts/`)
- Project Structure
- Local Development
- Prerequisites
- Quick Start
- 1. Install Python dependencies
- 2. Install frontend dependencies
- 3. Create .env from example
- Edit .env — for local dev, set BOTH:
- SKIP_AUTH=true
- ALLOW_UNSAFE_DEV_MODE=1
- 4. Start the API (Docker)
- 5. Start the frontend (separate terminal)
- Verifying the dev-mode gate
- Wait-for-ready helper you can source into each block
- --- 1. production-like boot ---
- --- 2. partial signals (SKIP_AUTH only) ---
- --- 3. full dev-mode activation ---

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Interactive Ontology Graph** —

### Getting started and usage: 1. Install Python dependencies

> uv sync --extra test

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────┐ │ Frontend (CloudFront

### Technology and requirements: Prerequisites

> Python 3.10+ uv (Python

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 630,078 |
| Shell | 81,009 |
| TypeScript | 54,114 |
| Dockerfile | 1,343 |
| HTML | 310 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws/agentcore
- pyproject.toml (capture: captured) — dependency clues: bedrock-agentcore, boto3, botocore, faker, fastapi, httpx, hypothesis, moto, pandas, pyarrow, pyjwt, pytest, python-dotenv, requests, strands-agents, strands-agents-tools, uvicorn
- api/Dockerfile (capture: captured)
- api/requirements.txt (capture: captured) — dependency clues: boto3, fastapi, pyjwt, python-dotenv, requests, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @types/d3, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, axios, d3, react, react-dom, react-router-dom, typescript, vite
- agents/athena_mcp/requirements.txt (capture: captured) — dependency clues: boto3, mcp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 8
- Forks at capture: 1
- Last updated: 2026-08-11T03:54:25Z
- Last pushed: 2026-07-22T04:14:18Z
- Topics: agentcore, aws, iceberg, lakehouse, semantic

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-semantic-lakehouse)
- [README](https://github.com/aws-samples/sample-semantic-lakehouse/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-semantic-lakehouse/issues)
- [Releases](https://github.com/aws-samples/sample-semantic-lakehouse/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
