# aws-samples/sample-automations-for-billing-transfer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automations-for-billing-transfer](https://github.com/aws-samples/sample-automations-for-billing-transfer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automations-for-billing-transfer/blob/main/README.md)
- README blob SHA: ada92723f63783449827c9047f506f4f79f312f9
- README bytes captured: 13872
- README truncated at capture limit: False
- Repository ID: 1280692308
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:14:47+00:00

### Short excerpt (up to 300 words)

> **Reacts to transfer events This sample deploys as The CDK app deploys **Node.js** 22.x (pinned in Least-privilege IAM roles CDK

### README headings

- Sample Automations for Billing Transfer
- What it does
- Architecture
- Prerequisites
- Getting Started
- 0. Install dependencies
- 1. Deploy the pipeline into a payer account
- Bootstrap CDK in the target account/region (first time per account only)
- The initial local deploy reads the Partner Central linked-account id from
- .env and seeds it into SSM for subsequent pipeline runs. Copy the example
- and set a real 12-digit account id, or synth will fail fast by design.
- edit .env: set PARTNER_CENTRAL_LINKED_ACCOUNT_ID=<your 12-digit account id>
- Deploy the pipeline stack (creates the CodeCommit repo + CodePipeline)
- 2. Add the CodeCommit repo as a git remote
- 3. Push to trigger the pipeline
- Multiple accounts (fleet)
- Development
- CUR Automation
- Managed S3 Bucket
- After deployment, get the bucket name
- Configuration
- Monitoring
- View Lambda logs
- List billing groups
- List CUR reports
- Troubleshooting
- Security
- Contributing
- License
- Changelog

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What it does

> **Reacts to transfer events

### Getting started and usage: Getting Started

> This sample deploys as

### Architecture and design: Architecture

> The CDK app deploys

### Technology and requirements: Prerequisites

> **Node.js** 22.x (pinned in

### Limitations and security: Security

> Least-privilege IAM roles CDK

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,700,553 |
| JavaScript | 38,707 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-lambda-powertools/idempotency, @aws-lambda-powertools/logger, @aws-lambda-powertools/metrics, @aws-lambda-powertools/tracer, @aws-sdk/client-billing, @aws-sdk/client-billingconductor, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-codepipeline, @aws-sdk/client-cost-and-usage-report-service, @aws-sdk/client-dynamodb, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-organizations, @aws-sdk/client-partnercentral-channel, @aws-sdk/client-s3, @aws-sdk/client-sns, @aws-sdk/client-sqs, @aws-sdk/client-ssm, @aws-sdk/client-sts

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-25T21:48:42Z
- Last pushed: 2026-10-17T13:49:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automations-for-billing-transfer)
- [README](https://github.com/aws-samples/sample-automations-for-billing-transfer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automations-for-billing-transfer/issues)
- [Releases](https://github.com/aws-samples/sample-automations-for-billing-transfer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
