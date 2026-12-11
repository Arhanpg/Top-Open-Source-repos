# aws-samples/serverless-video

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/serverless-video](https://github.com/aws-samples/serverless-video)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/serverless-video/blob/main/README.md)
- README blob SHA: 9301a03f6b940495da88ce325cc61784114f4ee1
- README bytes captured: 12013
- README truncated at capture limit: False
- Repository ID: 721544555
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:11:47+00:00

### Short excerpt (up to 300 words)

> Welcome to the serverlessVideo Browse the open issues The heart of serverlessVideo

### README headings

- serverlessVideo: A Serverless and Event-Driven Video Streaming Application
- Introduction
- Custom Plugins and Extensibility
- User Authentication and Roles
- Seamless Content Delivery
- Event-Driven Architecture
- Microservices Interaction
- Video Streaming Service
- Video Manager
- Post Processing Service
- Plugin manager Service
- Publisher Service
- Success Metrics
- 4.1 Success Metrics
- Number of Broadcasts
- Number of Views
- Number of Added Plugins
- Serverless Application Model (SAM)
- Continuous Integration and Continuous Deployment (CI/CD)
- AWS Services Utilized
- Amazon API Gateway
- Amazon DynamoDB
- AWS Step Functions
- Amazon EventBridge
- Amazon CloudFront
- Benefits of Serverless Architecture
- Cost Optimization
- Scalability and Performance
- Reduced Development Time
- High Availability and Fault Tolerance

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Welcome to the serverlessVideo

### Features and capabilities: Choose an Issue or Feature

> Browse the open issues

### Architecture and design: Event-Driven Architecture

> The heart of serverlessVideo

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 75,883 |
| TypeScript | 26,968 |
| Python | 5,419 |
| Makefile | 3,105 |
| Dockerfile | 118 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/pluginManager-extensionService/makefile (capture: captured)
- backend/00-baseCore/cognito-triggers/package.json (capture: captured) — dependency clues: @aws-sdk/client-eventbridge, crypto-secure-random-digit
- backend/channel_service/functions/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-iot-data-plane, @aws-sdk/client-ivs, @faker-js/faker, crypto-secure-random-digit
- backend/pluginManager-extensionService/code/package.json (capture: captured) — dependency clues: @aws-sdk/client-sfn
- backend/post-processing-video-service/ECS/Dockerfile (capture: captured)
- backend/post-processing-video-service/ECS/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws-sdk/client-sfn, fluent-ffmpeg, fs, path

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 71
- Forks at capture: 13
- Last updated: 2026-11-01T09:48:56Z
- Last pushed: 2026-01-09T13:48:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/serverless-video)
- [README](https://github.com/aws-samples/serverless-video/blob/main/README.md)
- [Issues](https://github.com/aws-samples/serverless-video/issues)
- [Releases](https://github.com/aws-samples/serverless-video/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
