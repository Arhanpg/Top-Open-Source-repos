# aws-samples/sample-multimodal-whatsapp-restaurant-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multimodal-whatsapp-restaurant-agent](https://github.com/aws-samples/sample-multimodal-whatsapp-restaurant-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multimodal-whatsapp-restaurant-agent/blob/main/README.md)
- README blob SHA: 8e9f78ff4eb727d1b06317c4c7121e9cc427e987
- README bytes captured: 37804
- README truncated at capture limit: False
- Repository ID: 1277446248
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:10:13+00:00

### Short excerpt (up to 300 words)

> This Guidance demonstrates how Prefer a visual, guided AWS Identity and Access **AWS CodeBuild cold start.**

### README headings

- Guidance for WhatsApp Ordering on AWS
- Table of Contents
- Overview
- User request flow
- Cost
- Sample Cost Table
- Prerequisites
- Operating System
- Third-party tools
- AWS account requirements
- Meta WhatsApp requirements
- AWS CDK bootstrap
- Supported Regions
- Automated Deployment
- 1. Preflight - verifies Node.js, npm, AWS CLI, git, AWS CDK bootstrap, and Amazon Bedrock model access.
- 2. Deploy with the default deployment prefix (qsr-wa).
- Guided web installer (optional)
- Connect the WhatsApp number (Meta side)
- Dependencies auto-install on first run (or run `npm install`).
- Pre-deploy: validate your access token, auto-discover the WABA + Phone Number ID,
- generate a Verify Token, and populate the three Secrets Manager containers.
- Post-deploy (after cdk-outputs/wa-webhook.json exists): set the webhook callback
- URL + Verify Token + subscribed fields, and subscribe the WABA. Idempotent.
- Verify the agent will actually reply (read-only end-to-end check):
- Manual Deployment
- Deployment Validation
- Running the Guidance
- Inputs
- Example conversation (text)
- Expected output

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This Guidance demonstrates how

### Getting started and usage: Guided web installer (optional)

> Prefer a visual, guided

### Technology and requirements: AWS account requirements

> AWS Identity and Access

### Limitations and security: Known issues

> **AWS CodeBuild cold start.**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 575,234 |
| JavaScript | 345,479 |
| Python | 341,896 |
| HTML | 165,477 |
| Shell | 102,893 |
| CSS | 17,385 |
| Dockerfile | 6,886 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/agentcore-memory/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, fast-check, jest, ts-jest, ts-node, typescript
- backend/backend-infrastructure/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- backend/network/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, fast-check, jest, ts-jest, ts-node, typescript
- backend/order-notifier/package.json (capture: captured) — dependency clues: @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, fast-check, jest, ts-jest, ts-node, typescript
- backend/synthetic-data/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-geo-places, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb
- scripts/web-ui-deployment/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-09-09T18:15:26Z
- Last pushed: 2026-11-13T10:44:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multimodal-whatsapp-restaurant-agent)
- [README](https://github.com/aws-samples/sample-multimodal-whatsapp-restaurant-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multimodal-whatsapp-restaurant-agent/issues)
- [Releases](https://github.com/aws-samples/sample-multimodal-whatsapp-restaurant-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
