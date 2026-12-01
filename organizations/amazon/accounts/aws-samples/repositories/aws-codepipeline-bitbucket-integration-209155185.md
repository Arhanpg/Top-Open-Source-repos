# aws-samples/aws-codepipeline-bitbucket-integration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-codepipeline-bitbucket-integration](https://github.com/aws-samples/aws-codepipeline-bitbucket-integration)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-codepipeline-bitbucket-integration/blob/master/README.md)
- README blob SHA: cfcdfa5bff2fc9dec569305facbf63da5be42785
- README bytes captured: 26181
- README truncated at capture limit: False
- Repository ID: 209155185
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Integrates AWS CodePipeline with the Bitbucket Server

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T05:24:06+00:00

### Short excerpt (up to 300 words)

> Webhooks eliminate polling overhead **V2 Architecture Improvements:** **Asynchronous Webhooks eliminate polling overhead Node.js 20.x or later **Security Controls:** **S3 Encryption**:

### README headings

- AWS CodePipeline Integration with Bitbucket Server
- Architecture Overview
- Key Features
- Security Implementation
- Prerequisites
- Deployment Guide
- Step 1: Clone Repository and Initial Setup
- Configure AWS region for deployment
- Verify region configuration
- Step 2: Configure AWS Credentials
- Configure AWS CLI with your credentials
- Validate AWS credentials and service permissions
- Or run directly with a specific region
- Basic credential validation
- Step 3: Deploy Infrastructure
- Option 1: Automated Deployment
- Option 2: Manual Deployment
- Step 4: Create and Configure the Bitbucket Personal Access Token
- End-to-End Testing
- Prerequisites
- Option 1: Automated Setup (Recommended)
- Option 2: Manual Setup
- Step 1: Create Test Pipeline
- Navigate to pipeline factory
- Deploy pipeline for test repository
- Step 2: Configure Bitbucket Project and Repository
- Step 3: Configure Webhook
- Step 4: Register DynamoDB Mapping
- Register repository-pipeline mapping
- Running Tests

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> Webhooks eliminate polling overhead

### Features and capabilities: Key Features

> **V2 Architecture Improvements:** **Asynchronous

### Architecture and design: Architecture Overview

> Webhooks eliminate polling overhead

### Technology and requirements: Prerequisites

> Node.js 20.x or later

### Limitations and security: Security Implementation

> **Security Controls:** **S3 Encryption**:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 334,694 |
| Shell | 182,368 |
| TypeScript | 6,321 |
| Python | 3,742 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-codepipeline, @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/client-secrets-manager, @aws-sdk/client-sqs, @aws-sdk/client-sts, @aws-sdk/lib-storage, @aws-sdk/s3-request-presigner, @jest/globals, aws-cdk-lib, aws-sdk-client-mock, axios, constructs, eslint, jest, nock, pino
- infra/bitbucket-integration-v2/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- infra/bitbucket-server-ecs/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- infra/pipeline-factory/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- app/bitbucket-integration-v2/repository-processor/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudwatch, @aws-sdk/client-codepipeline, @aws-sdk/client-s3, @aws-sdk/lib-storage, @aws-sdk/s3-request-presigner, axios, chai, mocha, nock, pino, sinon
- app/bitbucket-integration-v2/webhook-handler/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudwatch, @aws-sdk/client-sqs, axios, chai, mocha, pino, sinon

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 38
- Forks at capture: 37
- Last updated: 2026-06-03T12:22:06Z
- Last pushed: 2026-07-25T16:41:33Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-codepipeline-bitbucket-integration)
- [README](https://github.com/aws-samples/aws-codepipeline-bitbucket-integration/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-codepipeline-bitbucket-integration/issues)
- [Releases](https://github.com/aws-samples/aws-codepipeline-bitbucket-integration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
