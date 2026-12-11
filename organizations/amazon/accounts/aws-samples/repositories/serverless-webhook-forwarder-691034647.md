# aws-samples/serverless-webhook-forwarder

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/serverless-webhook-forwarder](https://github.com/aws-samples/serverless-webhook-forwarder)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/serverless-webhook-forwarder/blob/main/README.md)
- README blob SHA: b8cb689b4df66ef1fc255f19fa99be8a9ad879d0
- README bytes captured: 16553
- README truncated at capture limit: False
- Repository ID: 691034647
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless Webhook Forwarder

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:13:47+00:00

### Short excerpt (up to 300 words)

> Copyright Amazon.com, Inc. or

### README headings

- Serverless Webhook Forwarder
- How-to deploy the solution
- Setup Tailscale Account and credentials
- Deploy AWS solution components
- Step 1 - Deploy the AWS CDK stack
- Step 2 - Setup Tailscale OAuth Client
- Step 2.1 - Create tag
- Step 2.2 - Create the OAuth client
- Step 2.3 - Store OAuth credentials in AWS
- Step 3 - Deploy the DemoEC2 stack
- Step 4 - Update configuration files
- Step 4 - Test
- Clean up
- Remove Demo EC2 stack
- Remove Webhook Forwarder resources
- Additional Configuration Options
- Source IP restriction
- Proxy response

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Copyright Amazon.com, Inc. or

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 114,970 |
| Shell | 19,212 |
| JavaScript | 1,385 |
| Dockerfile | 1,024 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-authorizers-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @aws-lambda-powertools/logger, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, aws-lambda, cdk-nag, constructs, eslint, eslint-config-airbnb-base, eslint-config-airbnb-typescript, eslint-config-standard-with-typescript, eslint-plugin-import, eslint-plugin-n
- lib/authoriser/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @jest/globals, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-lambda, eslint, eslint-config-airbnb-base, eslint-config-airbnb-typescript, eslint-config-standard-with-typescript, eslint-plugin-import, eslint-plugin-n, eslint-plugin-promise, jest, jest-cli, ts-jest, typescript
- lib/layer/Dockerfile (capture: captured)
- lib/rotate-credentials/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-secrets-manager, @jest/globals, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-lambda, aws-sdk-client-mock, aws-sdk-client-mock-jest, eslint, eslint-config-airbnb-base, eslint-config-airbnb-typescript, eslint-config-standard-with-typescript, eslint-plugin-import, eslint-plugin-n, eslint-plugin-promise, jest, jest-cli
- lib/webhook-forwarder/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @jest/globals, @types/aws-lambda, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-lambda, eslint, eslint-config-airbnb-base, eslint-config-airbnb-typescript, eslint-config-standard-with-typescript, eslint-plugin-import, eslint-plugin-n, eslint-plugin-promise, jest, jest-cli, socks-proxy-agent, ts-jest, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 16
- Forks at capture: 0
- Last updated: 2026-09-19T21:47:01Z
- Last pushed: 2026-12-06T07:04:22Z
- Topics: aws-lambda-layers, cdk-pipelines, tailscale, webhook-forwarder

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/serverless-webhook-forwarder)
- [README](https://github.com/aws-samples/serverless-webhook-forwarder/blob/main/README.md)
- [Issues](https://github.com/aws-samples/serverless-webhook-forwarder/issues)
- [Releases](https://github.com/aws-samples/serverless-webhook-forwarder/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
