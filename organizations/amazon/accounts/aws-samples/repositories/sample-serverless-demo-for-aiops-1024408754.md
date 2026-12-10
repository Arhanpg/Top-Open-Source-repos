# aws-samples/sample-serverless-demo-for-aiops

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-demo-for-aiops](https://github.com/aws-samples/sample-serverless-demo-for-aiops)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-demo-for-aiops/blob/main/README.md)
- README blob SHA: 6977a924ab0d07e54822e06213e7781c9285d363
- README bytes captured: 3180
- README truncated at capture limit: False
- Repository ID: 1024408754
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:22:24+00:00

### Short excerpt (up to 300 words)

> Before deploying, install Lambda

### README headings

- serverless-demo-for-aiops
- Prerequisites
- Deployment Scripts
- Setup Script
- Common configuration - modify these values as needed
- Choose one of the error scenarios below by uncommenting it
- Scenario 1: Inject latency
- export INJECT_LATENCY=true
- export LATENCY_AMOUNT=800
- Scenario 2: Inject wrong IDs
- export INJECT_WRONG_IDS=true
- export WRONG_ID_PROBABILITY=75
- Scenario 3: Simulate Lambda throttling
- export SIMULATE_THROTTLING=true
- Scenario 4: Simulate DynamoDB throttling
- export SIMULATE_DYNAMODB_THROTTLING=true
- Scenario 5: Simulate S3 access errors
- export SIMULATE_S3_ACCESS_ERRORS=true
- Deploy the stack
- For scenarios 3 and 4, run the load generator after deployment:
- ./scripts/load-generator-dynamodb-throttle.sh <your-api-gateway-url>
- Quick Scenario Scripts
- Scenario 1: Latency Injection
- Scenario 2: Wrong ID Injection
- Scenario 3: Lambda Throttling
- injection script
- After deployment, run:
- ./scripts/load-generator-dynamodb-throttle.sh <your-api-gateway-url>
- undo scripts
- Scenario 4: DynamoDB Throttling

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Before deploying, install Lambda

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 21,911 |
| JavaScript | 13,626 |
| Shell | 6,568 |
| Python | 839 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, aws-embedded-metrics, aws-sdk, aws-xray-sdk-core, cdk-nag, constructs, jest, lambda-log, source-map-support, ts-jest, ts-node, typescript, uuid
- cdk/lambda/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-s3, @aws-sdk/lib-dynamodb, aws-xray-sdk-core

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 15
- Forks at capture: 0
- Last updated: 2026-01-27T13:05:28Z
- Last pushed: 2026-02-11T19:02:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-demo-for-aiops)
- [README](https://github.com/aws-samples/sample-serverless-demo-for-aiops/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-demo-for-aiops/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-demo-for-aiops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
