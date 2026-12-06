# aws-samples/reactive-refarch-cloudformation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/reactive-refarch-cloudformation](https://github.com/aws-samples/reactive-refarch-cloudformation)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/reactive-refarch-cloudformation/blob/master/README.md)
- README blob SHA: c921a2f28b92ca013168a5bb8772fa1988fbb8b1
- README bytes captured: 4623
- README truncated at capture limit: False
- Repository ID: 110166085
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Reactive Microservices Architectures with Amazon ECS, AWS Lambda, Amazon Kinesis Streams, Amazon ElastiCache, and Amazon DynamoDB

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T01:23:29+00:00

### Short excerpt (up to 300 words)

> The repository consists of This reference architecture provides

### README headings

- Reactive Microservices Architectures with Amazon ECS, AWS Fargate, AWS Lambda, Amazon Kinesis Data Streams, Amazon ElastiCache, and Amazon DynamoDB
- Overview
- Deployment
- Compile and upload Lambda functions
- Build Java app and container image
- Deploy CDK app
- Test the application
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The repository consists of

### Architecture and design: Reactive Microservices Architectures with Amazon ECS, AWS Fargate, AWS Lambda, Amazon Kinesis Data Streams, Amazon ElastiCache, and Amazon DynamoDB

> This reference architecture provides

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 34,962 |
| Rust | 18,289 |
| TypeScript | 8,174 |
| JavaScript | 1,135 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/reactive-cdk-app/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-redisdb, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- services/kinesis-consumer/Cargo.toml (capture: captured) — dependency clues: async-trait, aws-config, aws-sdk-dynamodb, aws-sdk-kinesis, aws_lambda_events, base64, lambda_runtime, lazy_static, quick-protobuf, serde, tokio, tracing, tracing-subscriber, uuid
- services/redis-updater/Cargo.toml (capture: captured) — dependency clues: async-trait, aws-config, aws-sdk-kinesis, aws_lambda_events, lambda_runtime, lazy_static, redis, serde, serde_json, tokio, tracing, tracing-subscriber
- services/tracking-service/reactive-quarkus/pom.xml (capture: captured) — dependency clues: ${quarkus.platform.artifact-id}, guava, kinesis, maven-compiler-plugin, maven-failsafe-plugin, maven-surefire-plugin, netty-nio-client, protobuf-java, quarkus-junit5, quarkus-maven-plugin, quarkus-redis-client, quarkus-vertx, reactive-vertx, vertx-web

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 132
- Forks at capture: 51
- Last updated: 2026-11-01T14:58:19Z
- Last pushed: 2026-09-09T02:23:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/reactive-refarch-cloudformation)
- [README](https://github.com/aws-samples/reactive-refarch-cloudformation/blob/master/README.md)
- [Issues](https://github.com/aws-samples/reactive-refarch-cloudformation/issues)
- [Releases](https://github.com/aws-samples/reactive-refarch-cloudformation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
