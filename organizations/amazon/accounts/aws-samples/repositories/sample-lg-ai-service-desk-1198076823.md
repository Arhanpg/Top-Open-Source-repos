# aws-samples/sample-lg-ai-service-desk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lg-ai-service-desk](https://github.com/aws-samples/sample-lg-ai-service-desk)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lg-ai-service-desk/blob/main/README.md)
- README blob SHA: e39a941e3f8d372cf11e5a5b966928dcb1881969
- README bytes captured: 22537
- README truncated at capture limit: False
- Repository ID: 1198076823
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:50:04+00:00

### Short excerpt (up to 300 words)

> This is a sample **Multi-Agent System**: Three specialized **Backend (Agent Core Runtime)** lg-service-desk/ ├── cdk/ # AWS CLI configured with **IAM Least Privilege**: Grant

### README headings

- Municipal Service Desk Agent
- Overview
- Key Features
- Technical Features
- Architecture
- Key Components
- CDK Infrastructure (`cdk/`)
- Python Runtime (`runtime/`)
- Web Frontend (`web/`)
- Deployment
- Prerequisites
- Deployment Patterns
- 1. INQUIRY Agent Only (No AppSync) - Fastest
- 2. Swarm Multi-Agent (No AppSync) - Fast
- 3. Swarm Multi-Agent (With AppSync) - Standard (Default)
- Basic Deployment Steps
- For highest speed requirements
- Or standard configuration
- Performance Comparison
- Deployment Output
- Uploading Documents to Knowledge Base
- Customization
- Adding Custom Logic
- Environment Variables
- Model Configuration
- Development
- Local Development
- Quick Start
- Set VITE_APP_USE_LOCAL_API=true in .env.local
- Development Using Remote AgentCore

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This is a sample

### Features and capabilities: Key Features

> **Multi-Agent System**: Three specialized

### Getting started and usage: Quick Start

> **Backend (Agent Core Runtime)**

### Architecture and design: Architecture

> lg-service-desk/ ├── cdk/ #

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Infrastructure Security

> **IAM Least Privilege**: Grant

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 184,514 |
| Python | 89,151 |
| Shell | 22,077 |
| Dockerfile | 2,336 |
| JavaScript | 1,188 |
| HTML | 385 |
| CSS | 59 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-s3vectors, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, deploy-time-build, esbuild, jest, ts-jest, ts-node, typescript
- runtime-single/Dockerfile (capture: captured)
- runtime-single/pyproject.toml (capture: captured) — dependency clues: boto3, fastapi, pydantic, python-dotenv, requests, strands-agents, strands-agents-tools, uvicorn
- runtime/Dockerfile (capture: captured)
- runtime/pyproject.toml (capture: captured) — dependency clues: boto3, fastapi, pydantic, python-dotenv, requests, strands-agents, strands-agents-tools, uvicorn
- web/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-cognito-identity, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-polly, @aws-sdk/client-transcribe-streaming, @aws-sdk/credential-provider-cognito-identity, @aws-sdk/util-dynamodb, @babylonjs/core, @babylonjs/gui, @babylonjs/loaders, @headlessui/react, @types/react, @types/react-dom, @types/react-router-dom, @types/readable-stream, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-08-02T06:28:04Z
- Last pushed: 2026-06-29T22:55:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lg-ai-service-desk)
- [README](https://github.com/aws-samples/sample-lg-ai-service-desk/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lg-ai-service-desk/issues)
- [Releases](https://github.com/aws-samples/sample-lg-ai-service-desk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
