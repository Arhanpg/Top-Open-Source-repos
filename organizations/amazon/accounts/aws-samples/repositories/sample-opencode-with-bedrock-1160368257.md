# aws-samples/sample-opencode-with-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-opencode-with-bedrock](https://github.com/aws-samples/sample-opencode-with-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-opencode-with-bedrock/blob/main/README.md)
- README blob SHA: 71d212f5a75cce379ec5247169053b8a5a3fd1a6
- README bytes captured: 16307
- README truncated at capture limit: False
- Repository ID: 1160368257
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:45:02+00:00

### Short excerpt (up to 300 words)

> flowchart TB OpenCode["OpenCode CLI"] **ECS Fargate**: Containerized router npm install flowchart TB OpenCode["OpenCode CLI"] AWS CLI configured (see **IAM Roles**: ECS task

### README headings

- OpenCode Stack
- Architecture Overview
- Key Features
- Project Structure
- Prerequisites
- AWS Configuration
- Quick Start
- 1. Install Dependencies
- 2. Configure AWS Credentials
- Configure credentials (see AWS Configuration section above)
- or
- 3. Deploy (Automated)
- Deploy everything
- Or deploy specific stacks
- 4. Deploy (Manual)
- Build CDK
- Bootstrap (first time only)
- Deploy all stacks
- Or deploy specific stacks (in order)
- 5. Build and Push Router Image
- --provenance=false --sbom=false pushes a single image manifest (not an OCI
- image index with attestations) so Amazon Inspector can scan it for CVEs.
- Configuration
- Environment Variables (Router)
- CDK Context
- API Endpoints
- Health Checks
- OpenAI-Compatible API
- API Key Management (JWT required)
- Example Request

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> flowchart TB OpenCode["OpenCode CLI"]

### Features and capabilities: Key Features

> **ECS Fargate**: Containerized router

### Getting started and usage: 1. Install Dependencies

> npm install

### Architecture and design: Architecture Overview

> flowchart TB OpenCode["OpenCode CLI"]

### Technology and requirements: Prerequisites

> AWS CLI configured (see

### Limitations and security: Security

> **IAM Roles**: ECS task

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 251,331 |
| Python | 216,903 |
| TypeScript | 207,178 |
| Shell | 88,138 |
| JavaScript | 8,744 |
| CSS | 8,181 |
| HTML | 3,512 |
| Dockerfile | 1,463 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @aws-sdk/client-s3, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript, zod
- auth/opencode-auth/go.mod (capture: captured) — dependency clues: github.com/inconshreveable/mousetrap, github.com/spf13/cobra, github.com/spf13/pflag
- services/router/Dockerfile (capture: captured)
- services/router/requirements.txt (capture: captured) — dependency clues: Pillow, aiohttp, aws-bedrock-token-generator, boto3
- services/share/lambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-lambda, @aws-sdk/client-s3, @types/aws-lambda, @types/node, typescript, zod
- services/share/websocket/package.json (capture: captured) — dependency clues: @aws-sdk/client-apigatewaymanagementapi, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 18
- Forks at capture: 6
- Last updated: 2026-10-17T08:52:08Z
- Last pushed: 2026-11-18T05:41:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-opencode-with-bedrock)
- [README](https://github.com/aws-samples/sample-opencode-with-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-opencode-with-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-opencode-with-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
