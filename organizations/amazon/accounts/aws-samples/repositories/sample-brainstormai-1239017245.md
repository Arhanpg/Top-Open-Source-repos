# aws-samples/sample-brainstormai

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-brainstormai](https://github.com/aws-samples/sample-brainstormai)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-brainstormai/blob/main/README.md)
- README blob SHA: 403a0e54c0d156529b3d94dc771a0e4fdc57f923
- README bytes captured: 11676
- README truncated at capture limit: False
- Repository ID: 1239017245
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:05:37+00:00

### Short excerpt (up to 300 words)

> Upload PDFs, URLs, or Every completed job stores Browser (React + Cloudscape) AWS account with CDK **Prompt injection protection** -

### README headings

- BrainstormAI
- What it does
- Architecture
- Project structure
- Infrastructure (CDK)
- Vector storage
- Generation pipeline
- Artifact caching
- Depth settings
- Supported languages (podcast)
- UI navigation
- Security
- Architecture decisions
- Why ECS over Step Functions
- Why RAG over direct LLM calls
- Token usage tracking
- Prerequisites
- Deployment
- 1. Install CDK dependencies
- 2. Deploy all stacks (first deploy — WS_CALLBACK_URL not yet known)
- 3. After ApiStack deploys, grab the WebSocket URL from the output, then redeploy ComputeStack
- 4. Build and deploy the frontend
- 5. Write config.json with the deployed API URLs
- 6. Upload frontend to S3
- 7. Invalidate CloudFront cache
- Reporting Security Issues
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> Upload PDFs, URLs, or

### Getting started and usage: Token usage tracking

> Every completed job stores

### Architecture and design: Architecture

> Browser (React + Cloudscape)

### Technology and requirements: Prerequisites

> AWS account with CDK

### Limitations and security: Security

> **Prompt injection protection** -

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 3,087,059 |
| TypeScript | 148,775 |
| CSS | 15,695 |
| JavaScript | 6,228 |
| Dockerfile | 1,442 |
| HTML | 364 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @cloudscape-design/components, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, react, react-dom, react-router-dom, reactflow, recharts, typescript, vite
- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- backend/lambdas/notebooks/requirements.txt (capture: captured) — dependency clues: boto3
- backend/workers/generation/Dockerfile (capture: captured)
- backend/workers/generation/requirements.txt (capture: captured) — dependency clues: boto3
- backend/workers/ingestion/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2026-08-13T04:10:05Z
- Last pushed: 2026-08-07T11:17:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-brainstormai)
- [README](https://github.com/aws-samples/sample-brainstormai/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-brainstormai/issues)
- [Releases](https://github.com/aws-samples/sample-brainstormai/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
