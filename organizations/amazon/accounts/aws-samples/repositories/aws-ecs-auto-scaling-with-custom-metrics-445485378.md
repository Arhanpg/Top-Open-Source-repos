# aws-samples/aws-ecs-auto-scaling-with-custom-metrics

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-ecs-auto-scaling-with-custom-metrics](https://github.com/aws-samples/aws-ecs-auto-scaling-with-custom-metrics)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-ecs-auto-scaling-with-custom-metrics/blob/main/README.md)
- README blob SHA: dd36c8d7fed61bd99d25958481ca2ea8fa7dd834
- README bytes captured: 12533
- README truncated at capture limit: False
- Repository ID: 445485378
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Auto scale the number of ECS tasks based on target scaling with custom metrics

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T08:20:07+00:00

### Short excerpt (up to 300 words)

> 1. A change or See CONTRIBUTING for more

### README headings

- AWS ECS auto-scaling with custom metrics (i.e. backlogPerTask)
- Background
- Objective
- Testing
- Important note
- Security
- License
- Getting started
- Pre-requisite
- Clone repository
- Create CI/CD Pipeline
- Build container image
- Deploy ECS Resource and Lambda Stack
- Implementation details
- PART 1: CI/CD Pipeline
- Components
- How it works
- PART 2: ECS resources
- Components
- How it works
- PART 3: Lambda resources
- Components
- How it works
- FAQ
- Why do we want to use custom metrics, _backlogPerTask_ as a scaling metric instead of readily available SQS metrics, _ApproximateNumberOfMessagesVisible_?
- How do we calculate the metric, _backlogPerTask_?
- How do I change the desired latency/processing time per jobs ?
- Screenshots
- Cloudwatch dashboard
- Target tracking alarm

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How it works

> 1. A change or

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| JavaScript | 22,459 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk-resource/package.json (capture: captured) — dependency clues: @aws-cdk/aws-ecs-patterns, aws-cdk, aws-cdk-lib, aws-sdk, constructs, jest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2025-10-17T01:27:03Z
- Last pushed: 2023-07-09T12:28:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-ecs-auto-scaling-with-custom-metrics)
- [README](https://github.com/aws-samples/aws-ecs-auto-scaling-with-custom-metrics/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-ecs-auto-scaling-with-custom-metrics/issues)
- [Releases](https://github.com/aws-samples/aws-ecs-auto-scaling-with-custom-metrics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
