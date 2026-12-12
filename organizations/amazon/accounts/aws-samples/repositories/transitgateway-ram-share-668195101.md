# aws-samples/transitgateway-ram-share

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/transitgateway-ram-share](https://github.com/aws-samples/transitgateway-ram-share)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/transitgateway-ram-share/blob/main/README.md)
- README blob SHA: 1a440a24367b020dd263ca3a682dcd2c3172af87
- README bytes captured: 2171
- README truncated at capture limit: False
- Repository ID: 668195101
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This CDK code creates an AWS Transit Gateway in a Central Account and using AWS Resource Access Manager (RAM), a resource share is created to share the Transit Gateway with other AWS account with in the same AWS Organisation. The code also performs a Transit Gateway VPC attachment with an already existing VPC in the Central Account.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T01:49:45+00:00

### Short excerpt (up to 300 words)

> This CDK code creates

### README headings

- Using AWS RAM to share AWS Transit Gateway with AWS CDK Python
- Overview
- Useful commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This CDK code creates

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,332 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: cdk-nag
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- node_modules/aws-cdk-lib/package.json (capture: captured) — dependency clues: @aws-cdk/asset-awscli-v1, @aws-cdk/asset-kubectl-v20, @aws-cdk/asset-node-proxy-agent-v5, @aws-cdk/cdk-build-tools, @aws-cdk/cfn2ts, @aws-cdk/cfnspec, @aws-cdk/custom-resource-handlers, @aws-cdk/pkglint, @aws-cdk/spec2cdk, @aws-sdk/client-account, @aws-sdk/client-acm, @aws-sdk/client-codepipeline, @aws-sdk/client-dynamodb, @aws-sdk/client-ecr, @aws-sdk/client-eks, @aws-sdk/client-lambda, @aws-sdk/client-route-53, @aws-sdk/client-s3, @aws-sdk/client-sfn, @aws-sdk/client-ssm
- node_modules/cdk-nag/Dockerfile (capture: captured)
- node_modules/cdk-nag/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, constructs, eslint, eslint-config-prettier, eslint-import-resolver-node, eslint-import-resolver-typescript, eslint-plugin-import, eslint-plugin-prettier, jest, jest-junit, jsii, jsii-diff, jsii-docgen, jsii-pacmak, jsii-rosetta
- node_modules/constructs/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 1
- Last updated: 2025-08-30T19:18:54Z
- Last pushed: 2025-04-10T02:13:28Z
- Topics: aws-organizations, resource-access-manager, transit-gateway, transit-gateway-attachment

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/transitgateway-ram-share)
- [README](https://github.com/aws-samples/transitgateway-ram-share/blob/main/README.md)
- [Issues](https://github.com/aws-samples/transitgateway-ram-share/issues)
- [Releases](https://github.com/aws-samples/transitgateway-ram-share/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
