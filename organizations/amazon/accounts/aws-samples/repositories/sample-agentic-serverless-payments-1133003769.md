# aws-samples/sample-agentic-serverless-payments

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-serverless-payments](https://github.com/aws-samples/sample-agentic-serverless-payments)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-serverless-payments/blob/main/README.md)
- README blob SHA: d16ef5a7008ae2311770c361fe0d02ab594b4822
- README bytes captured: 45190
- README truncated at capture limit: False
- Repository ID: 1133003769
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An open-source, serverless reference implementation for agentic commerce: pay-per-use generative AI, physical goods, and digital goods, where embedded wallets and autonomous AI agents settle USDC stablecoin micropayments over the x402 protocol using Amazon Bedrock AgentCore payments on AWS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:34:11+00:00

### Short excerpt (up to 300 words)

> **Autonomous payments** AgentCorePaymentsPlugin as The setup scripts handle The solution has two 1. AWS account with Wallet private keys are

### README headings

- Agentic Commerce with Amazon Bedrock AgentCore payments: Retail, Ecommerce, and Digital Assets
- Table of Contents
- Features
- Architecture
- Buyer flow
- Seller flows
- Provisioning (admin, one-time)
- Storefront seller (purchase)
- Image generation seller
- Refund (seller as payer)
- Architecture Details
- Payment Flow
- Payment Context
- Voice and Text Modes
- Seller Lambdas
- Deployment
- Prerequisites
- Quick Start
- Optional: Enable Privy Add Signer on the Frontend
- Manual Installation
- Step 1: Configure Environment
- Step 2: Install Dependencies
- Step 3: Deploy Backend Stack
- Step 4: Deploy Frontend
- Using the Platform
- Initial Setup (Admin)
- Using the Agent (User)
- Example Conversation
- Development and Testing
- Local Agent Development

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Autonomous payments** AgentCorePaymentsPlugin as

### Getting started and usage: Quick Start

> The setup scripts handle

### Architecture and design: Architecture

> The solution has two

### Technology and requirements: Prerequisites

> 1. AWS account with

### Limitations and security: Security

> Wallet private keys are

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 380,518 |
| Python | 147,495 |
| JavaScript | 84,052 |
| Shell | 30,426 |
| HTML | 9,100 |
| CSS | 1,122 |
| Dockerfile | 598 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured)
- backend/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, dotenv, jest, ts-jest, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @privy-io/react-auth, @radix-ui/react-avatar, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-scroll-area, @radix-ui/react-select, @radix-ui/react-separator, @radix-ui/react-switch, @radix-ui/react-tabs, @radix-ui/react-tooltip, @tailwindcss/vite, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, amazon-cognito-identity-js, clsx, eslint, eslint-plugin-react-hooks
- payment-agent/Dockerfile (capture: captured)
- payment-agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, botocore, fastapi, python-dotenv, requests, starlette, strands-agents, uvicorn, x402
- backend/lambdas/shared/requirements.txt (capture: captured) — dependency clues: boto3, botocore

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 5
- Last updated: 2026-12-04T21:05:33Z
- Last pushed: 2026-08-04T20:06:47Z
- Topics: agentcore-payments, agentic, agentic-commerce, agentic-payments, ai-agents, amazon-bedrock, amazon-bedrock-agentcore, autonomous-agents, aws, aws-agentcore, cryptocurrency, lambda, pay-per-use, payments, serverless, stablecoin, usdc, web3, x402, x402-agent

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-serverless-payments)
- [README](https://github.com/aws-samples/sample-agentic-serverless-payments/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-serverless-payments/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-serverless-payments/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
