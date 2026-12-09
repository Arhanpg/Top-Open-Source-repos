# aws-samples/sample-bedrock-experience-compressor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-experience-compressor](https://github.com/aws-samples/sample-bedrock-experience-compressor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-experience-compressor/blob/main/README.md)
- README blob SHA: 21482f1d017eb48ad4a6872be44f39202f7a5e9b
- README bytes captured: 4534
- README truncated at capture limit: False
- Repository ID: 1191705235
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:40:21+00:00

### Short excerpt (up to 300 words)

> npm install python3 -m **Architecture:** Monorepo with role-based Node.js 22+, Python 3.13+, No public S3 buckets

### README headings

- Experience Compressor
- UI/UX Demo Experience
- Quick Start
- Prerequisites
- Deploy from Scratch
- 1. Install dependencies
- 2. Build all packages
- 3. Bootstrap CDK (first time per account only)
- 4. Deploy all 9 CDK stacks (Cognito, DynamoDB, S3, Guardrail, Web, Technician API, Expert, Manager, unified API Gateway)
- 5. Seed demo data (Cognito users, synthetic reports, runbooks, photos, Bedrock analysis)
- 6. Build frontend with stack outputs and deploy to S3 + invalidate CloudFront
- Cleanup
- Architecture
- Key Roles
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> npm install python3 -m

### Architecture and design: Architecture

> **Architecture:** Monorepo with role-based

### Technology and requirements: Prerequisites

> Node.js 22+, Python 3.13+,

### Limitations and security: Security

> No public S3 buckets

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 264,240 |
| Python | 196,426 |
| JavaScript | 4,580 |
| Shell | 3,906 |
| HTML | 321 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, concurrently, eslint, prettier, typescript
- infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- scripts/requirements.txt (capture: captured) — dependency clues: boto3
- packages/api-authorizer/package.json (capture: captured) — dependency clues: aws-jwt-verify
- packages/api-expert/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/node, typescript
- packages/api-manager/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-04-01T12:13:43Z
- Last pushed: 2026-06-30T05:05:48Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-experience-compressor)
- [README](https://github.com/aws-samples/sample-bedrock-experience-compressor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-experience-compressor/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-experience-compressor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
