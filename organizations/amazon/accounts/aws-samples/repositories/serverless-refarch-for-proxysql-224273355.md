# aws-samples/serverless-refarch-for-proxysql

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/serverless-refarch-for-proxysql](https://github.com/aws-samples/serverless-refarch-for-proxysql)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/serverless-refarch-for-proxysql/blob/main/README.md)
- README blob SHA: 981074e36461315f41e84f318cd0638398755c88
- README bytes captured: 10632
- README truncated at capture limit: False
- Repository ID: 224273355
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Serverless Reference Architecture for ProxySQL

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T10:00:02+00:00

### Short excerpt (up to 300 words)

> **How to use ProxySQL yarn install This reference architecture aims

### README headings

- Serverless Reference Architecture for ProxySQL
- What is ProxySQL
- Why ProxySQL on AWS Fargate
- Benefits for AWS Lambda
- How to Deploy
- install required modules
- deploy with AWS CDK
- deploy in vpc-123456
- deploy in the default VPC
- Output Table
- MySQL connect to the `ProxySQL` admin interface
- mysql connect to the proxysql admin interface on Fargate tcp 6032
- Connect to the backend Aurora and create a `monitor` user
- Make sure the monitor is working
- Test the mysql read/write through the NLB
- Connect to the Aurora reader
- Clean up and destroy
- Custom MySQL backend
- Custom NLB VPC Subnets
- Custom master password Secret
- TODO
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is ProxySQL

> **How to use ProxySQL

### Getting started and usage: install required modules

> yarn install

### Architecture and design: Serverless Reference Architecture for ProxySQL

> This reference architecture aims

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 16,582 |
| Shell | 2,188 |
| Python | 1,912 |
| JavaScript | 1,202 |
| Dockerfile | 427 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-cdk/aws-apigatewayv2-alpha, @aws-cdk/aws-apigatewayv2-integrations-alpha, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, constructs, esbuild, eslint, eslint-import-resolver-node, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, json-schema, npm-check-updates, projen, ts-jest
- dockerAssets.d/bootstrap/Dockerfile (capture: captured)
- dockerAssets.d/proxysql/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 49
- Forks at capture: 11
- Last updated: 2026-09-30T07:48:05Z
- Last pushed: 2022-10-05T20:30:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/serverless-refarch-for-proxysql)
- [README](https://github.com/aws-samples/serverless-refarch-for-proxysql/blob/main/README.md)
- [Issues](https://github.com/aws-samples/serverless-refarch-for-proxysql/issues)
- [Releases](https://github.com/aws-samples/serverless-refarch-for-proxysql/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
