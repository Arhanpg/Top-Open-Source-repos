# aws-samples/aws-organizations-tag-inventory

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-organizations-tag-inventory](https://github.com/aws-samples/aws-organizations-tag-inventory)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-organizations-tag-inventory/blob/main/README.md)
- README blob SHA: 6bf9207e90f1ef4477ac8342e6dbed0918a259b8
- README bytes captured: 13665
- README truncated at capture limit: False
- Repository ID: 674297141
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project provides a solution to AWS customers for reporting on what tags exists, the resources they are applied to, and what resources don't have tags across their entire AWS organization. The solution is designed to be deployed in an AWS Organization with multiple accounts.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T02:34:20+00:00

### Short excerpt (up to 300 words)

> The solution consists of All accounts (central and This repository is provided

### README headings

- aws-organizations-tag-inventory
- Security notice
- Known issue: unscoped write access to the central tag-inventory bucket
- If you have already deployed this sample
- Reporting security issues
- Architecture
- Spoke Account State Machine
- Deployment
- Prerequisites
- Deployment
- Deploy central stack
- Deploy a single spoke stack
- Deploy multiple spoke stacks using Cloudformation StackSets
- QuickSight Dashboard
- Removal Policies
- A note on service quotas
- A note on AWS Resource Explorer Search API limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The solution consists of

### Technology and requirements: Prerequisites

> All accounts (central and

### Limitations and security: Security notice

> This repository is provided

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 189,329 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-athena, @aws-sdk/client-ec2, @aws-sdk/client-iam, @aws-sdk/client-organizations, @aws-sdk/client-quicksight, @aws-sdk/client-resource-explorer-2, @aws-sdk/client-s3, @aws-sdk/client-ssm, @aws-sdk/client-sts, @aws-sdk/credential-providers, @npmcli/arborist, @smithy/shared-ini-file-loader, @types/aws-lambda, @types/jest, @types/node, @types/npm-packlist, @types/npmcli__arborist, @types/prompts, @types/uuid

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 25
- Forks at capture: 12
- Last updated: 2026-12-04T21:14:08Z
- Last pushed: 2026-12-04T21:12:49Z
- Topics: aws, awsorganizations, awstagging

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-organizations-tag-inventory)
- [README](https://github.com/aws-samples/aws-organizations-tag-inventory/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-organizations-tag-inventory/issues)
- [Releases](https://github.com/aws-samples/aws-organizations-tag-inventory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
