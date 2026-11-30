# aws-samples/aws-cdk-lambda-container

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cdk-lambda-container](https://github.com/aws-samples/aws-cdk-lambda-container)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-cdk-lambda-container/blob/master/README.md)
- README blob SHA: d04dc221db02ca19591f3bfda5d43747462532e9
- README bytes captured: 23208
- README truncated at capture limit: False
- Repository ID: 330251072
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Build APIs Using container image support for AWS Lambda with AWS CDK

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T14:12:45+00:00

### Short excerpt (up to 300 words)

> RUN npm install This Here are the steps In order to implement

### README headings

- Building APIs using container image support for AWS Lambda
- Contributors
- Prerequisites
- Architecture
- Create and configure AWS Cloud9 environment
- Create Amazon DynamoDB Movies Table
- Load Sample data into Movies Table
- Query Data
- Create Lambda functions
- list.js function:
- get.js function:
- Create Dockerfile
- Alternatively, you can pull the base image from Docker Hub: amazon/aws-lambda-nodejs:12
- Copy the Lambda functions
- Install NPM dependencies for function
- Build Docker image
- Test Lambda Functions locally
- Deploy Lambda Functions using container image support
- Install AWS CDK
- Creating AWS resources using the CDK
- DynamoDB table
- Lambda functions
- Lambda proxy integrations
- HTTP API
- HTTP API Routes
- Provision AWS resources using the AWS CDK
- Test the HTTP API
- AWS API Gateway (AWS Management Console)
- AWS Lambda 1ms billing
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install NPM dependencies for function

> RUN npm install This

### Architecture and design: Architecture

> Here are the steps

### Technology and requirements: Prerequisites

> In order to implement

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 4,086 |
| TypeScript | 3,618 |
| Shell | 444 |
| Dockerfile | 287 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-apigatewayv2, @aws-cdk/aws-apigatewayv2-integrations, @aws-cdk/aws-dynamodb, @aws-cdk/aws-ec2, @aws-cdk/aws-ecr, @aws-cdk/aws-ecs, @aws-cdk/aws-elasticloadbalancingv2, @aws-cdk/aws-iam, @aws-cdk/aws-logs, @aws-cdk/core, @types/jest, @types/node, aws-cdk, jest, path, source-map-support, ts-jest, ts-node, typescript
- DynamoDB/package.json (capture: captured) — dependency clues: aws-sdk
- src/movie-service/Dockerfile (capture: captured)
- src/movie-service/package.json (capture: captured) — dependency clues: lambda-log

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 41
- Forks at capture: 6
- Last updated: 2024-08-13T03:40:13Z
- Last pushed: 2023-04-10T21:36:44Z
- Topics: api, api-gateway, aws, cdk, http, lambda

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cdk-lambda-container)
- [README](https://github.com/aws-samples/aws-cdk-lambda-container/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-cdk-lambda-container/issues)
- [Releases](https://github.com/aws-samples/aws-cdk-lambda-container/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
