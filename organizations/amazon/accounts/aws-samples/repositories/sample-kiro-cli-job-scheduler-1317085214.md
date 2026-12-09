# aws-samples/sample-kiro-cli-job-scheduler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kiro-cli-job-scheduler](https://github.com/aws-samples/sample-kiro-cli-job-scheduler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kiro-cli-job-scheduler/blob/main/README.md)
- README blob SHA: fb51888075d9cf8b7294dd6df83590b99b259266
- README bytes captured: 10728
- README truncated at capture limit: False
- Repository ID: 1317085214
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A serverless platform to schedule and run Kiro CLI agent tasks on AWS — EventBridge, Lambda, ECS Fargate, DynamoDB, Cognito.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:15:39+00:00

### Short excerpt (up to 300 words)

> **Scheduled Jobs** — Cron-style git clone <repo-url> && graph LR UI[Web UI] Node.js 20+ pnpm 9+ **API Key Isolation**: Each

### README headings

- Kiro CLI Job Scheduler
- Features
- Architecture
- Job Execution Flow
- Project Structure
- Prerequisites
- Quick Start (Local Mode)
- Clone and install
- Start local stack (LocalStack + API + Web + Worker)
- Access the UI at http://localhost:3000
- AWS Deployment
- 1. Configure AWS credentials
- 2. Deploy infrastructure
- Option A: Terraform (recommended)
- Option B: CDK
- 3. Build and push the Docker image
- 4. Deploy frontend
- Create .env.local with values from Terraform outputs
- Build the static site
- Upload to S3
- Invalidate CloudFront cache
- Configuration
- Environment Variables (API)
- Environment Variables (Frontend)
- API Reference
- Security
- Cost Estimation
- Cleanup
- Terraform
- CDK

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Scheduled Jobs** — Cron-style

### Getting started and usage: Clone and install

> git clone <repo-url> &&

### Architecture and design: Architecture

> graph LR UI[Web UI]

### Technology and requirements: Prerequisites

> Node.js 20+ pnpm 9+

### Limitations and security: Security

> **API Key Isolation**: Each

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 218,527 |
| HCL | 33,576 |
| Shell | 12,725 |
| JavaScript | 1,795 |
| CSS | 1,410 |
| Dockerfile | 918 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @typescript-eslint/eslint-plugin, @typescript-eslint/parser, eslint, playwright, typescript
- docker/Dockerfile (capture: captured)
- packages/api/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-ecs, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-scheduler, @aws-sdk/client-secrets-manager, @aws-sdk/client-sns, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @kiro-scheduler/shared, @types/aws-lambda, @types/uuid, esbuild, typescript, uuid, vitest, zod
- packages/infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, tsx, typescript, vitest
- packages/shared/package.json (capture: captured) — dependency clues: typescript, vitest, zod
- packages/web/package.json (capture: captured) — dependency clues: @kiro-scheduler/shared, @radix-ui/react-slot, @types/node, @types/react, @types/react-dom, autoprefixer, aws-amplify, class-variance-authority, clsx, eslint, eslint-config-next, lucide-react, next, postcss, react, react-dom, tailwind-merge, tailwindcss, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-30T10:17:41Z
- Last pushed: 2026-11-04T01:39:27Z
- Topics: aws, aws-cdk, aws-lambda, dynamodb, ecs-fargate, eventbridge, kiro, sample-code, serverless, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kiro-cli-job-scheduler)
- [README](https://github.com/aws-samples/sample-kiro-cli-job-scheduler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kiro-cli-job-scheduler/issues)
- [Releases](https://github.com/aws-samples/sample-kiro-cli-job-scheduler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
