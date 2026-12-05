# aws-samples/http-api-aws-fargate-cdk

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/http-api-aws-fargate-cdk](https://github.com/aws-samples/http-api-aws-fargate-cdk)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/http-api-aws-fargate-cdk/blob/master/README.md)
- README blob SHA: daf914b55c8b4f013c5ff941518fc418a13c35b3
- README bytes captured: 23667
- README truncated at capture limit: False
- Repository ID: 304501935
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Build HTTP API Based Services using Amazon API Gateway, AWS PrivateLink, AWS Fargate and AWS CDK

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:31:14+00:00

### Short excerpt (up to 300 words)

> Prior to the availability The AWS Cloud Development As shown in Fig In order to implement

### README headings

- Building HTTP API-based services using Amazon API Gateway, AWS PrivateLink, AWS Fargate and AWS CDK
- Introduction
- Prerequisites
- Architecture
- Create and configure AWS Cloud9 environment
- Build two sample microservices
- Clone the GitHub repository
- Build and test book-service locally
- Build and test author-service locally
- Create Amazon ECR repositories
- Push images to Amazon ECR
- Examine the CDK code for FargateVpclinkStack and HttpApiStack
- Creating AWS resources using the CDK
- **FargateVpclinkStack**
- **HttpApiStack**
- Provision AWS resources using the CDK
- Install AWS CDK
- Test the Http Api
- Cleanup
- Conclusion

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Prior to the availability

### Getting started and usage: Install AWS CDK

> The AWS Cloud Development

### Architecture and design: Architecture

> As shown in Fig

### Technology and requirements: Prerequisites

> In order to implement

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 9,306 |
| JavaScript | 3,815 |
| HTML | 1,440 |
| Dockerfile | 640 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/singleAccount/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-apigatewayv2, @aws-cdk/aws-ec2, @aws-cdk/aws-ecr, @aws-cdk/aws-ecs, @aws-cdk/aws-elasticloadbalancingv2, @aws-cdk/aws-iam, @aws-cdk/aws-logs, @aws-cdk/aws-servicediscovery, @aws-cdk/core, @types/jest, @types/node, aws-cdk, jest, source-map-support, ts-jest, ts-node, typescript
- src/author-service/Dockerfile (capture: captured)
- src/author-service/package.json (capture: captured) — dependency clues: express
- src/book-service/Dockerfile (capture: captured)
- src/book-service/package.json (capture: captured) — dependency clues: express

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 27
- Forks at capture: 5
- Last updated: 2026-04-02T00:17:10Z
- Last pushed: 2023-07-31T21:19:38Z
- Topics: api, apigateway, aws-cdk, fargate, httpapi

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/http-api-aws-fargate-cdk)
- [README](https://github.com/aws-samples/http-api-aws-fargate-cdk/blob/master/README.md)
- [Issues](https://github.com/aws-samples/http-api-aws-fargate-cdk/issues)
- [Releases](https://github.com/aws-samples/http-api-aws-fargate-cdk/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
