# aws-samples/baseline-environment-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/baseline-environment-on-aws](https://github.com/aws-samples/baseline-environment-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/baseline-environment-on-aws/blob/main/README.md)
- README blob SHA: 3d7ab4b78ef10de3cea9bf1881f2bcffb6398dfd
- README bytes captured: 16698
- README truncated at capture limit: False
- Repository ID: 360516538
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Baseline Environment on AWS(BLEA) is a set of reference CDK template to establish secure baseline on standalone-account or ControlTower based multi-account AWS environment. This solution provides basic and extensible guardrail with AWS security services and end-to-end sample CDK code for typical system architecture. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T09:24:58+00:00

### Short excerpt (up to 300 words)

> npm ci The ECS web application npm ci Even after deploying the

### README headings

- Baseline Environment on AWS
- Governance Architecture
- Operation patterns
- Multi-Account Governance (with Control Tower)
- Standalone Governance (with Individual account)
- Baseline Architecture
- Multi-Account (With Control Tower)
- Standalone (With Individual account)
- Stack Architecture (Standalone)
- Governance baselines
- Guest System Sample Architectures List
- Deployment flow
- Prerequisites
- a. runtime
- b. development environment
- Typical Deployment Procedure
- Implementation Procedure
- 1. Checkout the repository and initialize the project
- 1-1. Checkout a repository
- 1-2. Initializing a project
- install dependencies
- 1-3. Setting up a Git pre-commit hook
- 2. Set your AWS CLI credentials
- 3. Create an account for deployment
- 3-1. Create a new account
- 3-2. Set up Slack in preparation for using AWS Chatbot
- 4. Deploy a governance base
- 4-1. Set deployment parameters
- 4-2. Deploy a governance base
- 4-3. (Optional) Set up other baseline setups manually

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install dependencies

> npm ci

### Architecture and design: Guest System Sample Architectures List

> The ECS web application

### Technology and requirements: install dependencies

> npm ci

### Limitations and security: 5-4. Remediation of security issues

> Even after deploying the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 283,808 |
| JavaScript | 4,735 |
| Python | 2,961 |
| Mermaid | 1,811 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @eslint/js, @types/jest, @types/node, eslint, eslint-config-prettier, knip, lint-staged, prettier, simple-git-hooks, typescript, typescript-eslint
- usecases/blea-gov-base-ct/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- usecases/blea-gov-base-standalone/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, ts-node, typescript
- usecases/blea-guest-ec2-app-sample/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- usecases/blea-guest-ecs-app-sample/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- usecases/blea-guest-fsxn-data-analytics-sample/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Unknown
- Stars at capture: 477
- Forks at capture: 73
- Last updated: 2026-11-26T04:48:38Z
- Last pushed: 2026-11-22T23:18:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/baseline-environment-on-aws)
- [README](https://github.com/aws-samples/baseline-environment-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/baseline-environment-on-aws/issues)
- [Releases](https://github.com/aws-samples/baseline-environment-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
