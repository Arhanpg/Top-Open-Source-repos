# aws-samples/sample-deepseek-ocr-selfhost

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-deepseek-ocr-selfhost](https://github.com/aws-samples/sample-deepseek-ocr-selfhost)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-deepseek-ocr-selfhost/blob/main/README.md)
- README blob SHA: 814655f8a96bc121b80443d2df2b56be0a387e84
- README bytes captured: 10770
- README truncated at capture limit: False
- Repository ID: 1099632388
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Here is a way to self host the Deep Seek OCR model in AWS without Bedrock. This allows for you to run OCR jobs at the scale you need without the limits of token costs.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:05:12+00:00

### Short excerpt (up to 300 words)

> This project implements a **Storage Optimization:** S3 lifecycle npm install This project implements a **GPU Instances**: g4dn.xlarge (1x **Security Groups**: Restrictive ingress/egress

### README headings

- DeepSeek OCR Pipeline - CDK Implementation
- 🏗️ Architecture Overview
- Key Architecture Decisions
- 📋 System Requirements
- Hardware Requirements
- Software Dependencies
- 🚀 Quick Start
- 1. Prerequisites
- Install dependencies
- Configure AWS credentials
- Bootstrap CDK (if first time)
- 2. Build and Deploy
- Build the DeepSeek-OCR Docker image
- Deploy to development environment
- Deploy to production environment
- 3. Test the API
- Health check
- Process a PDF
- 🏛️ Architecture Components
- 1. DeepSeek-OCR Container (`docker/`)
- 2. Infrastructure (`src/constructs/`)
- ECR Repository (`deepseek-ocr-ecr.ts`)
- Networking (`networking.stack.ts`)
- ECS Cluster (`deepseek-ocr-ecs.ts`)
- API Gateway (`api-gateway.stack.ts`)
- Data Storage (`data-storage.ts`)
- 3. Cost Optimization Features
- 💰 Cost Analysis
- Monthly Operational Costs
- Cost Comparison vs Alternatives

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 🏗️ Architecture Overview

> This project implements a

### Features and capabilities: 3. Cost Optimization Features

> **Storage Optimization:** S3 lifecycle

### Getting started and usage: Install dependencies

> npm install

### Architecture and design: 🏗️ Architecture Overview

> This project implements a

### Technology and requirements: Hardware Requirements

> **GPU Instances**: g4dn.xlarge (1x

### Limitations and security: Network Security

> **Security Groups**: Restrictive ingress/egress

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 165,169 |
| TypeScript | 91,834 |
| HTML | 14,069 |
| HCL | 7,725 |
| Shell | 5,696 |
| Dockerfile | 3,074 |
| JavaScript | 998 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-ecr, @aws-sdk/client-ecs, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-sagemaker-a2i-runtime, @aws-sdk/client-sfn, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @aws-sdk/util-dynamodb, @stylistic/eslint-plugin, @types/aws-lambda, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda, aws-sdk, axios
- docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 2
- Last updated: 2026-06-17T18:46:34Z
- Last pushed: 2026-03-05T22:12:59Z
- Topics: deepseek-ocr, llm, ocr, self-host

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-deepseek-ocr-selfhost)
- [README](https://github.com/aws-samples/sample-deepseek-ocr-selfhost/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-deepseek-ocr-selfhost/issues)
- [Releases](https://github.com/aws-samples/sample-deepseek-ocr-selfhost/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
