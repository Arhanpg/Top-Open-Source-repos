# aws-samples/aws-control-tower-webhook-notifications

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-control-tower-webhook-notifications](https://github.com/aws-samples/aws-control-tower-webhook-notifications)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-control-tower-webhook-notifications/blob/master/README.md)
- README blob SHA: 1d0fb6050ca3cc7f7cd72aac43a125b1236845ad
- README bytes captured: 1655
- README truncated at capture limit: False
- Repository ID: 268643890
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This cdk package installs a Lambda function, with an associated IAM role, and subscribes the Lambda function to Control Tower aggregate security notifications. In the event of a Control Tower rule violation (e.g. publicly accessible S3 bucket), the Lambda sends a notification to a web hook.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T06:19:19+00:00

### Short excerpt (up to 300 words)

> Admin access to the

### README headings

- Control Tower Notification Enabler
- Prerequisites
- MacOS / Linux
- Windows

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Admin access to the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 3,818 |
| PowerShell | 3,230 |
| Shell | 2,589 |
| Python | 2,392 |
| JavaScript | 624 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-iam, @aws-cdk/aws-lambda, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/core, @types/jest, @types/node, aws-cdk, jest, source-map-support, ts-jest, ts-node, typescript
- lib/requirements.txt (capture: captured) — dependency clues: boto3, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 4
- Last updated: 2026-02-04T22:00:18Z
- Last pushed: 2023-05-17T03:57:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-control-tower-webhook-notifications)
- [README](https://github.com/aws-samples/aws-control-tower-webhook-notifications/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-control-tower-webhook-notifications/issues)
- [Releases](https://github.com/aws-samples/aws-control-tower-webhook-notifications/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
