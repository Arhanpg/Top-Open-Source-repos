# aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams](https://github.com/aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams/blob/main/README.md)
- README blob SHA: 4a885f2c6c555214dd04dda7808f108fad9d54a2
- README bytes captured: 4963
- README truncated at capture limit: False
- Repository ID: 402777722
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

When dealing with real-time data it is often required to send that data over the internet to various sources. Various technologies have enabled this such as web sockets and long polling. Recently server-sent events (SSE) has become a popular technology to push updates to clients. Ingesting this type of data source into AWS requires a client to be running continuously to receive those events. This sample shows how to connect to an SSE endpoint using AWS Fargate. This sample creates a docker image with a simple SSE client which publishes to an Amazon Kinesis Data Streams stream, then we simply store the event data in Amazon S3.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T15:11:13+00:00

### Short excerpt (up to 300 words)

> 1. <a href="https://aws.amazon.com/ecs/">Amazon Elastic 1. Apache Maven 3.5 See CONTRIBUTING for more

### README headings

- Ingest Server-Sent Events (SSE) using AWS Fargate
- Architecture
- Example SSE use cases:
- Requirements To Compile
- Compiling
- Setup
- Parameter Options
- Resource Cleanup
- CloudFormation
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 1. <a href="https://aws.amazon.com/ecs/">Amazon Elastic

### Technology and requirements: Requirements To Compile

> 1. Apache Maven 3.5

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 27,897 |
| Dockerfile | 359 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pom.xml (capture: captured) — dependency clues: aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams-parent, maven-compiler-plugin
- cdk/pom.xml (capture: captured) — dependency clues: assertj-core, aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams-cdk, core, ecr-assets, ecs, exec-maven-plugin, junit-jupiter-api, junit-jupiter-engine, kinesis, kinesisfirehose, kinesisfirehose-destinations, maven-compiler-plugin, s3
- sse-client/pom.xml (capture: captured) — dependency clues: amazon-kinesis-client, aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams, bom, commons-cli, copy-rename-maven-plugin, junit, maven-assembly-plugin, okhttp, okhttp-sse, slf4j-api, slf4j-simple
- cdk/docker/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 18
- Forks at capture: 1
- Last updated: 2026-03-19T02:30:22Z
- Last pushed: 2026-01-26T21:40:01Z
- Topics: ecs, fargate, kinesis, server-sent-events

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams)
- [README](https://github.com/aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams/issues)
- [Releases](https://github.com/aws-samples/aws-fargate-server-sent-events-sse-amazon-kinesis-data-streams/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
