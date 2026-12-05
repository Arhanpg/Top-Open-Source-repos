# aws-samples/cross-account-private-api-patterns

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cross-account-private-api-patterns](https://github.com/aws-samples/cross-account-private-api-patterns)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cross-account-private-api-patterns/blob/main/README.md)
- README blob SHA: dfdcacb1fef9111f373e5bea30f0926f36813891
- README bytes captured: 10014
- README truncated at capture limit: False
- Repository ID: 575054241
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Examples for consuming Private API Gateway across AWS Accounts

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T22:10:28+00:00

### Short excerpt (up to 300 words)

> The examples are provisioned To use a custom

### README headings

- AWS Cross Account Private API Patterns
- Getting Started :checkered_flag:
- Pattern 1. Cross account via VPC endpoint :electric_plug:
- Step 1: Deploy the consumer account VPC [ConsumerVpcStack]
- Step 2: Deploy the producer private API Gateway application [ProducerStack]
- Step 3: Deploy the consumer application [ConsumerApiStack]
- Testing
- Pattern 2. Cross account using mTLS :closed_lock_with_key:
- Prerequisites
- Step 1: Deploy the producer account stack [ProducerStack]
- Step 2: Deploy the consumer account stack [ConsumerStack]
- Cleanup :moneybag:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started :checkered_flag:

> The examples are provisioned

### Technology and requirements: Prerequisites

> To use a custom

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 64,945 |
| Python | 14,352 |
| JavaScript | 628 |
| Dockerfile | 183 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- mtls/Dockerfile (capture: captured)
- alb-mtls/consumer/package.json (capture: captured) — dependency clues: @aws-sdk/client-ec2, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-secrets-manager, @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, axios, cdk-nag, constructs, esbuild, jest, source-map-support, ts-jest, ts-node, typescript
- alb-mtls/producer/package.json (capture: captured) — dependency clues: @aws-sdk/client-ec2, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-route-53, @aws-sdk/client-secrets-manager, @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, jest, source-map-support, ts-jest, ts-node, typescript
- vpc-endpoint/consumer/package.json (capture: captured) — dependency clues: @aws-sdk/client-ec2, @aws-sdk/client-elastic-load-balancing-v2, @aws-sdk/client-secrets-manager, @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, axios, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- vpc-endpoint/producer/package.json (capture: captured) — dependency clues: @aws-sdk/client-secrets-manager, @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- alb-mtls/producer/api/package.json (capture: captured) — dependency clues: @types/aws-lambda, @types/jest, @types/node, @types/pg, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-sdk, esbuild, esbuild-jest, eslint, eslint-config-prettier, eslint-plugin-prettier, jest, prettier, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 25
- Forks at capture: 3
- Last updated: 2026-09-10T14:12:34Z
- Last pushed: 2026-11-18T05:23:12Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cross-account-private-api-patterns)
- [README](https://github.com/aws-samples/cross-account-private-api-patterns/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cross-account-private-api-patterns/issues)
- [Releases](https://github.com/aws-samples/cross-account-private-api-patterns/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
