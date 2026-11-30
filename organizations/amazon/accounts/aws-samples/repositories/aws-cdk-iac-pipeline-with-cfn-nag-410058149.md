# aws-samples/aws-cdk-iac-pipeline-with-cfn-nag

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cdk-iac-pipeline-with-cfn-nag](https://github.com/aws-samples/aws-cdk-iac-pipeline-with-cfn-nag)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-cdk-iac-pipeline-with-cfn-nag/blob/main/README.md)
- README blob SHA: 706a475341585b6a5a0ec5ebd891daeedec5db73
- README bytes captured: 8804
- README truncated at capture limit: False
- Repository ID: 410058149
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample pipeline that allows you to manage your infrastructure via cdk while using the aws multi-account strategy.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T14:03:56+00:00

### Short excerpt (up to 300 words)

> The pipeline consists of cd pipeline npm install 3 AWS accounts (1 See CONTRIBUTING for more

### README headings

- Simple IaC pipeline based CDK for multi account with Cfn-nag
- About this pipeline
- Prerequisites
- Deploy pipeline
- 1. Clone source
- 2. Install pacakges
- 3. Set up CDK on Toolchain Account
- install CDK
- Bootstraping CDK
- 4. Set up Toolchain, DEV, PRD Account Id on .env
- copy sample env file to your own .env
- YOU HAVE TO CHANGE BELOW ACCOUNT ID WITH YOURS
- 5. Deploy pipeline stack
- Deploy eks with pipeline
- 1. Set up CDK on DEV and Prd Account
- Bootstraping CDK on DEV
- Bootstraping CDK on PRD
- 2. Add additional policy on DEV and PRD cdk role
- Add additional policy on DEV
- result will be similiar with below
- 3. Push IaC code to CodeCommit
- Add new git-remote on cloning repo
- Push your source to Codecommit
- 4. Check AWS Codepipeline on AWS management console on Toolchain Account
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: About this pipeline

> The pipeline consists of

### Getting started and usage: 2. Install pacakges

> cd pipeline npm install

### Technology and requirements: Prerequisites

> 3 AWS accounts (1

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 5,443 |
| JavaScript | 1,137 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-eks, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/aws-sqs, @aws-cdk/core, @types/jest, @types/node, aws-cdk, cdk-assume-role-credential-plugin, jest, ts-jest, ts-node, typescript
- pipeline/package.json (capture: captured) — dependency clues: @aws-cdk/assert, @aws-cdk/aws-codebuild, @aws-cdk/aws-codecommit, @aws-cdk/aws-codepipeline, @aws-cdk/aws-codepipeline-actions, @aws-cdk/aws-iam, @aws-cdk/aws-sns, @aws-cdk/aws-sns-subscriptions, @aws-cdk/aws-sqs, @aws-cdk/core, @aws-cdk/pipelines, @types/jest, @types/node, aws-cdk, dotenv, jest, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2026-01-22T02:09:36Z
- Last pushed: 2023-07-09T14:54:11Z
- Topics: cdk, cfn-nag, codepipeline, iac, multi-account, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cdk-iac-pipeline-with-cfn-nag)
- [README](https://github.com/aws-samples/aws-cdk-iac-pipeline-with-cfn-nag/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-cdk-iac-pipeline-with-cfn-nag/issues)
- [Releases](https://github.com/aws-samples/aws-cdk-iac-pipeline-with-cfn-nag/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
