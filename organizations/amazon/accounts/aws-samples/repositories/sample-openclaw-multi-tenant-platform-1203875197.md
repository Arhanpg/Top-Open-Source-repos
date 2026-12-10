# aws-samples/sample-openclaw-multi-tenant-platform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-openclaw-multi-tenant-platform](https://github.com/aws-samples/sample-openclaw-multi-tenant-platform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-openclaw-multi-tenant-platform/blob/main/README.md)
- README blob SHA: f1ff331b6be5e3b4ae4a1ae9ae045d375ea2088e
- README bytes captured: 12682
- README truncated at capture limit: False
- Repository ID: 1203875197
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Multi-tenant AI assistant platform on Amazon EKS. One-command deploy, scale-to-zero per user, powered by Amazon Bedrock.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:43:25+00:00

### Short excerpt (up to 300 words)

> **One tenant per user** git clone https://github.com/snese/sample-openclaw-multi-tenant-platform.git cd Path-based routing via Gateway AWS CLI v2 + Each isolation layer buys

### README headings

- OpenClaw Platform
- Architecture
- Features
- Architecture
- Getting Started
- Quick Start
- Step-by-Step
- Prerequisites
- 1. Configure
- Edit cdk/cdk.json -- fill in context values (see cdk.json.example for full list)
- 2. Deploy (one command)
- 3. Test
- Tenant Management
- Security
- Security model
- Cost
- Documentation
- Project Structure
- Cleanup
- Upgrading
- 1. Infrastructure + AWS Lambda code + Auth UI (AWS CDK deploys all three)
- 2. Re-apply platform manifests
- 3. Auth UI (if you use deploy-auth-ui.sh instead of AWS CDK BucketDeployment)
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **One tenant per user**

### Getting started and usage: Quick Start

> git clone https://github.com/snese/sample-openclaw-multi-tenant-platform.git cd

### Architecture and design: Architecture

> Path-based routing via Gateway

### Technology and requirements: Prerequisites

> AWS CLI v2 +

### Limitations and security: Security model

> Each isolation layer buys

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 129,357 |
| TypeScript | 69,880 |
| HTML | 32,666 |
| Python | 31,565 |
| Makefile | 1,838 |
| Go Template | 1,354 |
| JavaScript | 1,298 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- auth-ui/package.json (capture: captured) — dependency clues: @eslint/js, @jest/globals, eslint, jest, jest-environment-jsdom, jsdom, pixelmatch, pngjs, puppeteer
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/lambda-layer-kubectl-v35, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- cdk/lambda/post-confirmation/requirements.txt (capture: captured) — dependency clues: boto3
- helm/charts/openclaw-platform/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 43
- Forks at capture: 9
- Last updated: 2026-11-05T01:29:20Z
- Last pushed: 2026-10-17T12:23:04Z
- Topics: ai-assistant, argocd, aws, bedrock, cdk, eks, keda, multi-tenant, scale-to-zero

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-openclaw-multi-tenant-platform)
- [README](https://github.com/aws-samples/sample-openclaw-multi-tenant-platform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-openclaw-multi-tenant-platform/issues)
- [Releases](https://github.com/aws-samples/sample-openclaw-multi-tenant-platform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
