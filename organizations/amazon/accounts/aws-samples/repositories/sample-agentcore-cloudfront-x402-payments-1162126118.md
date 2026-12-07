# aws-samples/sample-agentcore-cloudfront-x402-payments

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-cloudfront-x402-payments](https://github.com/aws-samples/sample-agentcore-cloudfront-x402-payments)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-cloudfront-x402-payments/blob/main/README.md)
- README blob SHA: d3b9ae8e9ba0048664570b26f9365c55bcf92b8a
- README bytes captured: 16502
- README truncated at capture limit: False
- Repository ID: 1162126118
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS payment demo of x402 using Bedrock AgentCore, Strands SDK, and CloudFront.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:59:58+00:00

### Short excerpt (up to 300 words)

> This project demonstrates a flowchart LR Browser["🌐 Browser"] AWS Account with Bedrock IAM SigV4 authentication via

### README headings

- x402 Payments using Amazon Bedrock AgentCore
- Overview
- Architecture
- Payment Flow
- Stack
- Project Structure
- Two CloudFront Distributions
- Deployed URLs
- Wallet Addresses (Base Sepolia Testnet)
- Agent Tools
- Prerequisites
- Quick Start
- 1. Clone and setup
- 2. Configure credentials
- Payer agent - set AgentCore Payments config
- Edit payer-agent/.env → set MANAGER_ARN, PAYMENT_SESSION_ID, etc.
- Seller infrastructure - set your wallet address
- Edit seller-infrastructure/.env → set PAYMENT_RECIPIENT_ADDRESS
- 3. Deploy seller infrastructure
- 4. Set up AgentCore Payments
- 5. Deploy payer infrastructure
- 6. Deploy payer agent
- 7. Run Web UI
- Configure the web UI
- Edit web-ui/.env.local:
- VITE_API_ENDPOINT=http://localhost:8080        (local backend API server)
- VITE_AWS_REGION=us-west-2                      (your AWS region)
- VITE_SELLER_URL=https://dXXXXXXXXXXXXX.cloudfront.net  (from step 3)
- In one terminal, start the backend API server:
- In another terminal, start the frontend:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates a

### Architecture and design: Architecture

> flowchart LR Browser["🌐 Browser"]

### Technology and requirements: Prerequisites

> AWS Account with Bedrock

### Limitations and security: Security

> IAM SigV4 authentication via

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 570,069 |
| TypeScript | 255,347 |
| CSS | 56,637 |
| Shell | 36,700 |
| Dockerfile | 732 |
| JavaScript | 616 |
| HTML | 355 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- payer-agent/Dockerfile (capture: captured)
- payer-agent/pyproject.toml (capture: captured) — dependency clues: boto3, fastapi, httpx, mypy, opentelemetry-api, opentelemetry-exporter-otlp, opentelemetry-instrumentation-httpx, opentelemetry-propagator-aws-xray, opentelemetry-sdk, opentelemetry-sdk-extension-aws, pydantic, pytest, pytest-asyncio, pytest-cov, python-dotenv, pyyaml, ruff, strands-agents, strands-agents-tools, uvicorn
- payer-infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, ts-node, typescript
- seller-infrastructure/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @types/aws-lambda, @types/jest, @types/node, @x402/core, @x402/evm, aws-cdk, aws-cdk-lib, cdk-nag, constructs, dotenv, jest, ts-jest, ts-node, typescript
- web-ui-infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- web-ui/package.json (capture: captured) — dependency clues: @eslint/js, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, typescript, typescript-eslint, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 25
- Forks at capture: 11
- Last updated: 2026-10-19T23:30:05Z
- Last pushed: 2026-10-19T23:29:57Z
- Topics: agentic-ai, aws, aws-bedrock, aws-cloudfront, aws-lambda, coinbase, crypto, cryptocurrency, x402, x402-payment

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-cloudfront-x402-payments)
- [README](https://github.com/aws-samples/sample-agentcore-cloudfront-x402-payments/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-cloudfront-x402-payments/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-cloudfront-x402-payments/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
