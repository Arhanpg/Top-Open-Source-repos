# aws-samples/sample-agentic-idp-evaluation-framework

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-idp-evaluation-framework](https://github.com/aws-samples/sample-agentic-idp-evaluation-framework)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-idp-evaluation-framework/blob/main/README.md)
- README blob SHA: 49bf91d74006929357c16c8cf7eab437ec49ede0
- README bytes captured: 18067
- README truncated at capture limit: False
- Repository ID: 1222905589
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Evaluate, compare, and recommend the optimal AWS document processing approach for your use case.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:18:35+00:00

### Short excerpt (up to 300 words)

> **33 capabilities** across 8 npm install Three architectural principles worth

### README headings

- ONE IDP Evaluation Framework
- What you get
- Architecture at a glance
- Features
- Quick Start (local dev)
- 1. Install
- 2. Configure — copy template and fill in your AWS values
- Minimum .env for local demo:
- AWS_REGION=us-west-2
- USE_LOCAL_STORAGE=true
- AUTH_PROVIDER=none
- BDA_PROFILE_ARN=arn:aws:bedrock:us-west-2:<account>:data-automation-profile/us.data-automation-v1  (optional)
- 3. Build shared types (required once, and after any skills/capability changes)
- 4. Start dev servers (backend :3001 + frontend :5173)
- Verified end-to-end locally
- Upload a sample and run Claude Haiku 4.5 text extraction
- Response: { "documentId": "...", "s3Uri": "local:///...", "previewUrl": "/api/files/..." }
- → SSE: preview_start → method_result → preview_done
- Project structure
- Tech Stack
- Processing methods
- Environment variables
- Deployment
- Terraform
- For existing deployments preserving state:
- CDK
- Authentication
- Security
- Hardening applied to this repo
- Known trust assumptions / TODOs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **33 capabilities** across 8

### Getting started and usage: 1. Install

> npm install

### Architecture and design: Architecture at a glance

> Three architectural principles worth

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,313,376 |
| JavaScript | 101,057 |
| HCL | 68,889 |
| MDX | 45,110 |
| HTML | 3,560 |
| Python | 3,109 |
| Makefile | 1,605 |
| Dockerfile | 1,531 |
| Shell | 640 |
| CSS | 100 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- package.json (capture: captured) — dependency clues: concurrently, typescript
- infrastructure-cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, ts-node, typescript
- infrastructure/Makefile (capture: captured)
- packages/backend/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-data-automation-runtime, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-sagemaker-runtime, @aws-sdk/client-sts, @aws-sdk/client-textract, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @idp/shared, @smithy/protocol-http, @smithy/signature-v4, @strands-agents/sdk, @types/cors, @types/express, @types/multer, @types/uuid, cors
- packages/docs/package.json (capture: captured) — dependency clues: @tailwindcss/postcss, @types/mdx, @types/node, @types/react, @types/react-dom, fumadocs-core, fumadocs-mdx, fumadocs-ui, next, postcss, react, react-dom, tailwindcss, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 1
- Last updated: 2026-09-04T13:07:44Z
- Last pushed: 2026-07-27T18:25:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-idp-evaluation-framework)
- [README](https://github.com/aws-samples/sample-agentic-idp-evaluation-framework/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-idp-evaluation-framework/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-idp-evaluation-framework/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
