# aws-samples/enterprise-controls-catalog-via-aws-audit-manager

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/enterprise-controls-catalog-via-aws-audit-manager](https://github.com/aws-samples/enterprise-controls-catalog-via-aws-audit-manager)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/enterprise-controls-catalog-via-aws-audit-manager/blob/main/README.md)
- README blob SHA: 6f744f205f3e180db29224f9301103e88a6610c6
- README bytes captured: 4607
- README truncated at capture limit: False
- Repository ID: 384822140
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

In this solution, we will walk through the steps required to automatically create and maintain a custom enterprise controls catalog and assessment framework using AWS Audit Manager. AWS Audit Manager helps you continuously audit your AWS usage to simplify how you assess risk and compliance with regulations and industry standards. The proposed solution enables the Controls Owner team to help design, build IT controls that can be easily customised and audited.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:23:51+00:00

### Short excerpt (up to 300 words)

> Companies go through audit The proposed solution enables See CONTRIBUTING for more

### README headings

- Enterprise Custom Controls using Audit Manager
- Prerequisite
- Solution Overview
- Architecture:
- Step 1 : Control owner load the controls as code (Controls and Framework) to S3 bucket
- Step 2 : Controls yaml file uploaded into S3 triggers lambda function to process the control file
- Step 3: Lambda function process the control file and creates or updates the existing control into Audit Manager.
- Step 4: Controls Framework yaml uploaded into S3 triggers lambda function to process the controls framework file
- Step 5: Lambda function validates the control framework file and updates the controls frameowrk library in Audit Manager
- Deployment
- Contributors
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> Companies go through audit

### Architecture and design: Architecture:

> The proposed solution enables

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 23,494 |
| JavaScript | 3,065 |
| Shell | 1,667 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/js-yaml, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, ansi-regex, aws-cdk, aws-cdk-lib, constructs, eslint, eslint-config-prettier, eslint-config-typescript, eslint-plugin-header, eslint-plugin-prettier, jest, lodash, prettier, set-value, source-map-support, tmpl
- lambda/package.json (capture: captured) — dependency clues: @types/aws-lambda, ansi-regex, aws-sdk, clean-webpack-plugin, jest, js-yaml, tmpl, ts-jest, ts-loader, typescript, webpack, webpack-cli

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 18
- Forks at capture: 6
- Last updated: 2026-06-10T17:00:07Z
- Last pushed: 2023-10-17T07:24:17Z
- Topics: auditmanager, controls, risks

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/enterprise-controls-catalog-via-aws-audit-manager)
- [README](https://github.com/aws-samples/enterprise-controls-catalog-via-aws-audit-manager/blob/main/README.md)
- [Issues](https://github.com/aws-samples/enterprise-controls-catalog-via-aws-audit-manager/issues)
- [Releases](https://github.com/aws-samples/enterprise-controls-catalog-via-aws-audit-manager/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
