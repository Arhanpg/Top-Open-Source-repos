# aws-samples/sample-bedrock-spend-budget-guardrails

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-spend-budget-guardrails](https://github.com/aws-samples/sample-bedrock-spend-budget-guardrails)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-spend-budget-guardrails/blob/main/README.md)
- README blob SHA: e14f8e95076fabf0134e3000dda474ae2da4b3b8
- README bytes captured: 52842
- README truncated at capture limit: False
- Repository ID: 1302685462
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Near-real-time Amazon Bedrock spend metering per IAM principal, with automatic budget enforcement via customer-managed IAM Deny policies. CDK, Lambda, and a Cloudscape web app.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:53:37+00:00

### Short excerpt (up to 300 words)

> Common question — especially ⚡ **Sub-30-second enforcement** — git clone git@github.com:<your-fork-owner>/sample-bedrock-spend-budget-guardrails.git cd Full diagram + the AWS account with admin **CloudWatch dashboards** + per-alarm

### README headings

- Budget controls for Amazon Bedrock spend — a sample
- ✨ Features
- 🏗️ Architecture
- 📸 Screenshots
- 1 · See your Bedrock spend
- 2 · Enforce a budget
- 3 · Investigate, attribute, govern
- 🆔 Identity coverage
- What about API keys?
- Action coverage
- API-surface coverage — which endpoint you call
- 🛠️ Setup
- ⚡ One command (recommended for a first install)
- Fork this repo on GitHub first — the GitOps pipeline deploys from YOUR fork.
- Prerequisites
- Optional: multi-account / Org-wide enrollment
- Activate CloudFormation organizations-access (lets the home account
- target OUs in StackSet operations).
- Enable StackSets trusted access (lets SERVICE_MANAGED StackSets
- auto-provision the AWSCloudFormationStackSetExecutionRole in member
- accounts — eliminates the per-member bootstrap CFN that
- SELF_MANAGED would otherwise require).
- Step 1 — Clone + install
- Step 2 — Configure operator-specific values
- → edit bbg:githubOwner first, or pass your own JSON inline.
- Step 3 — Establish the GitHub CodeStar connection
- Approve at: https://console.aws.amazon.com/codesuite/settings/connections
- Then store the ARN where the pipeline expects it:
- Step 4 — Bootstrap CDK + deploy the pipeline
- Home region + us-east-1 (WAF/cert) — the minimum for the default home-only config.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What about API keys?

> Common question — especially

### Features and capabilities: ✨ Features

> ⚡ **Sub-30-second enforcement** —

### Getting started and usage: Step 1 — Clone + install

> git clone git@github.com:<your-fork-owner>/sample-bedrock-spend-budget-guardrails.git cd

### Architecture and design: 🏗️ Architecture

> Full diagram + the

### Technology and requirements: Prerequisites

> AWS account with admin

### Limitations and security: Observability + security

> **CloudWatch dashboards** + per-alarm

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 1,697,082 |
| Python | 318,679 |
| Shell | 24,750 |
| JavaScript | 12,449 |
| HTML | 422 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/node, tsx, typescript
- infra/package.json (capture: captured) — dependency clues: @aws-sdk/client-organizations, @aws-sdk/client-ssm, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, tsx, typescript, vitest
- lambda/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-lambda-powertools/metrics, @aws-lambda-powertools/tracer, @aws-sdk/client-athena, @aws-sdk/client-bedrock, @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-budgets, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-codepipeline, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-organizations, @aws-sdk/client-pricing, @aws-sdk/client-s3
- web/package.json (capture: captured) — dependency clues: @cloudscape-design/collection-hooks, @cloudscape-design/components, @cloudscape-design/global-styles, @codemirror/lang-yaml, @codemirror/theme-one-dark, @testing-library/jest-dom, @testing-library/react, @types/react, @types/react-dom, @uiw/react-codemirror, @vitejs/plugin-react, aws-amplify, cookie-es, jsdom, react, react-dom, react-router, tsx, typescript, vite
- lambda/python/readiness/requirements.txt (capture: captured) — dependency clues: boto3, defusedcsv

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 4
- Last updated: 2026-10-28T23:57:59Z
- Last pushed: 2026-12-04T22:46:17Z
- Topics: amazon-bedrock, aws, aws-cdk, cloudscape, cost-management, finops, generative-ai, iam, sample, serverless, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-spend-budget-guardrails)
- [README](https://github.com/aws-samples/sample-bedrock-spend-budget-guardrails/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-spend-budget-guardrails/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-spend-budget-guardrails/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
