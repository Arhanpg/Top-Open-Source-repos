# aws-samples/sample-solar-image-verification-duplication-check

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-solar-image-verification-duplication-check](https://github.com/aws-samples/sample-solar-image-verification-duplication-check)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-solar-image-verification-duplication-check/blob/main/README.md)
- README blob SHA: d76496130ad94c8f2ffabc6d65fb545f571785b5
- README bytes captured: 16079
- README truncated at capture limit: False
- Repository ID: 1321676800
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:50:48+00:00

### Short excerpt (up to 300 words)

> 1. User uploads a cd frontend && npm Editable source: solar-portal-architecture.drawio All Node.js 18+ Python 3 All Lambdas run in

### README headings

- Solar Panel Verification Portal // Image Verification and Analysis using Computer Vision & AWS Cloud
- What It Does
- Architecture
- Portal UI
- Tech Stack
- Project Structure
- Verification Pipeline
- Step 1: Quality Check (Amazon Rekognition)
- Step 2: Duplication Check (Titan + pgvector)
- Step 3: Index Image
- Step 4: Store Result
- Schema (created automatically by the `db_init` custom resource)
- Error handling & auto-expiry
- API
- Upload flow
- Key Thresholds
- Prerequisites
- Deployment
- Use Case 1 — Source code delivered as a zip in the S3 bucket
- 1. Download the source zip from the customer S3 bucket
- 2. Unzip and enter the project
- 3. Run the end-to-end deploy
- Use Case 2 — Deploy directly with AWS CDK
- What deploy.py does
- Customer-configurable options
- Manual CDK steps (equivalent, for debugging a single stage)
- 1. Install dependencies
- 2. Bootstrap the account/region (one-time)
- 3. Deploy the stack
- 4. Wire the API URL, build, and publish the frontend to Amplify

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> 1. User uploads a

### Getting started and usage: 1. Install dependencies

> cd frontend && npm

### Architecture and design: Architecture

> Editable source: solar-portal-architecture.drawio All

### Technology and requirements: Prerequisites

> Node.js 18+ Python 3

### Limitations and security: Security Posture (POC)

> All Lambdas run in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,064,629 |
| TypeScript | 49,820 |
| CSS | 19,698 |
| C | 6,034 |
| HTML | 749 |
| Swift | 686 |
| Shell | 310 |
| JavaScript | 307 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @types/react, @types/react-dom, @vitejs/plugin-react, axios, framer-motion, react, react-dom, react-dropzone, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-07T10:51:52Z
- Last pushed: 2026-10-23T10:09:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-solar-image-verification-duplication-check)
- [README](https://github.com/aws-samples/sample-solar-image-verification-duplication-check/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-solar-image-verification-duplication-check/issues)
- [Releases](https://github.com/aws-samples/sample-solar-image-verification-duplication-check/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
