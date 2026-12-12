# aws-samples/unified-log-aggregation-and-analytics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/unified-log-aggregation-and-analytics](https://github.com/aws-samples/unified-log-aggregation-and-analytics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/unified-log-aggregation-and-analytics/blob/main/README.md)
- README blob SHA: 1db91923dfa1593f8f40e738535fba0d54481c26
- README bytes captured: 17853
- README truncated at capture limit: False
- Repository ID: 415039617
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The proposed solution shows and approach to unify and centralize logs across different compute platforms like EC2, ECS, EKS and Lambda with Kinesis Data Firehose using log collection agents (EC2 Kinesis agent), log routers (Fluentbit and Firelens) and lambda extension. We can easily deploy the solution presented here on the customer site using the CDK scripts packaged part of this article. Amazon managed Elastic search with Kibana is used to visualize the logs collected across different applications running on different compute platforms.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T01:54:08+00:00

### Short excerpt (up to 300 words)

> Our customers want to To implement this solution,

### README headings

- Unified log aggregation and analytics across compute platforms
- Introduction
- Customer benefits
- Solution overview
- Amazon EC2
- Amazon ECS
- Amazon EKS
- Amazon Lambda
- Prerequisites
- Build the code
- Deploy the code
- Generate logs
- Visualize the logs
- Cleanup
- Conclusion
- Resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Our customers want to

### Technology and requirements: Prerequisites

> To implement this solution,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,206,578 |
| Shell | 2,258 |
| JavaScript | 2,127 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/aws-ecs, @aws-cdk/aws-ecs-patterns, @aws-cdk/aws-eks, @aws-cdk/aws-iam, @aws-cdk/aws-kinesisfirehose, @aws-cdk/aws-lambda-nodejs, @aws-cdk/aws-opensearchservice, @aws-cdk/aws-s3, @aws-cdk/core, @types/jest, @types/node, aws-cdk, cdk8s, cdk8s-plus-17, jest, source-map-support, ts-jest, ts-node

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 14
- Forks at capture: 2
- Last updated: 2025-12-03T15:42:38Z
- Last pushed: 2023-10-17T06:12:59Z
- Topics: aggregation, analytics, ecs, eks, elasticsearch, kinesis-firehose, lambda, log, metrics, monitoring, observability, operations

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/unified-log-aggregation-and-analytics)
- [README](https://github.com/aws-samples/unified-log-aggregation-and-analytics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/unified-log-aggregation-and-analytics/issues)
- [Releases](https://github.com/aws-samples/unified-log-aggregation-and-analytics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
