# aws-samples/aws-serverless-books-api-sample

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-serverless-books-api-sample](https://github.com/aws-samples/aws-serverless-books-api-sample)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-serverless-books-api-sample/blob/main/README.md)
- README blob SHA: 69c379bbf4cc40d80f6a94ab1d81713f16ccdc59
- README bytes captured: 16229
- README truncated at capture limit: False
- Repository ID: 305656505
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Books API using Amazon API Gateway, AWS Lambda and Amazon DynamoDB while AWS SAM for IaC. CI/CD pipeline provisioned with AWS CDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:56:38+00:00

### Short excerpt (up to 300 words)

> Application is an RESTful Node.js v24 npm 11 See CONTRIBUTING for more

### README headings

- Amazon API Gateway using AWS SAM <!-- omit in toc -->
- Architecture
- Requirements
- Project Structure
- Using SAM to deploy the app
- Using SAM Accelerate for development
- Testing your lambda locally
- Testing and verification
- Monitoring
- Tracing
- CI/CD
- Getting a token to manually test the API
- Want to contribute? <!-- omit in toc -->
- Security <!-- omit in toc -->
- License <!-- omit in toc -->

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> Application is an RESTful

### Technology and requirements: Requirements

> Node.js v24 npm 11

### Limitations and security: Security <!-- omit in toc -->

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 18,325 |
| JavaScript | 7,773 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pipeline/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- src/books/create-pre-traffic/package.json (capture: captured) — dependency clues: @aws-sdk/client-codedeploy, @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @types/aws-lambda, @types/node, esbuild, ts-node, typescript
- src/books/create/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @types/aws-lambda, @types/chai, @types/mocha, @types/node, aws-sdk-client-mock, aws-xray-sdk-core, chai, esbuild, mocha, ts-node, typescript
- src/books/get-all/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @types/aws-lambda, @types/chai, @types/mocha, @types/node, @types/uuid, aws-sdk-client-mock, aws-xray-sdk-core, chai, esbuild, mocha, ts-node, typescript, uuid
- src/books/tests/package.json (capture: captured) — dependency clues: @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, axios, chai, mocha, uuid

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 73
- Forks at capture: 24
- Last updated: 2026-10-05T13:35:19Z
- Last pushed: 2026-10-21T00:47:16Z
- Topics: amazon-api-gateway, amazon-cognito, amazon-dynamodb, aws-cdk, aws-lambda, aws-sam, aws-sam-cli, cicd, pipeline, x-ray

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-serverless-books-api-sample)
- [README](https://github.com/aws-samples/aws-serverless-books-api-sample/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-serverless-books-api-sample/issues)
- [Releases](https://github.com/aws-samples/aws-serverless-books-api-sample/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
