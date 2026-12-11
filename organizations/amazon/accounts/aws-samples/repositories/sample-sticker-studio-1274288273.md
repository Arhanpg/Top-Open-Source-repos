# aws-samples/sample-sticker-studio

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-sticker-studio](https://github.com/aws-samples/sample-sticker-studio)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-sticker-studio/blob/main/README.md)
- README blob SHA: c9f1d46f9f8d478f6cc8784552684c6d9e3e8645
- README bytes captured: 21450
- README truncated at capture limit: False
- Repository ID: 1274288273
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:27:46+00:00

### Short excerpt (up to 300 words)

> cd backend && uv 1. User logs in AWS CLI configured with Security controls are enforced

### README headings

- AWS Sticker Studio
- How it works
- Architecture
- Frontend — Next.js on Amazon Elastic Container Service (Amazon ECS) AWS Fargate
- CDN — CloudFront
- API — API Gateway + Lambda
- Storage — S3
- Auth — Cognito
- CDK Stacks
- Prerequisites
- Quick start
- Install dependencies
- Deploy to dev (us-east-1 by default)
- Deployment options
- Dry run
- Custom region
- Production (requires domain + certificate)
- Environment variables
- Local development
- Frontend
- Backend tests
- CDK synth (validate templates)
- Supported regions
- Teardown
- Security
- Security Implementation
- 1. Encryption at Rest
- backend/stacks/bucketStack.py
- 2. Authentication and Authorization
- backend/stacks/cognitoStack.py

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> cd backend && uv

### Architecture and design: How it works

> 1. User logs in

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security Implementation

> Security controls are enforced

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 122,742 |
| TypeScript | 89,445 |
| Shell | 17,801 |
| JavaScript | 3,678 |
| Dockerfile | 1,655 |
| CSS | 653 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs, requests
- frontend/Dockerfile (capture: captured)
- frontend/package.json (capture: captured) — dependency clues: @eslint/eslintrc, @radix-ui/react-slot, @radix-ui/react-tabs, @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, canvas, class-variance-authority, clsx, embla-carousel-react, eslint, eslint-config-next, fast-check, jose, jsdom, lucide-react, next

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-11-17T10:30:39Z
- Last pushed: 2026-10-03T13:18:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-sticker-studio)
- [README](https://github.com/aws-samples/sample-sticker-studio/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-sticker-studio/issues)
- [Releases](https://github.com/aws-samples/sample-sticker-studio/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
