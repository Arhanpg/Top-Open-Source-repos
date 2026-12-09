# aws-samples/sample-code-on-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-on-bedrock](https://github.com/aws-samples/sample-code-on-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-on-bedrock/blob/main/README.md)
- README blob SHA: cf3843e8a82331d830646f7aa734015d8dff11a6
- README bytes captured: 25744
- README truncated at capture limit: False
- Repository ID: 1292440347
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:13:12+00:00

### Short excerpt (up to 300 words)

> npm ci **AWS account** with Bedrock

### README headings

- Code on Bedrock
- Quickstart
- 1. Install root deps (so the pinned CDK is available for bootstrap)
- 2. Bootstrap CDK in every region you deploy to (home + any additional Bedrock regions)
- npx cdk bootstrap aws://$CDK_ACCOUNT/eu-west-1   # if you add additionalRegions
- 3. Build, test, and deploy everything.
- deploy.sh installs deps, builds the static web UI, compiles the CDK app,
- runs tests, deploys all stacks, then syncs the frontend + model rates.
- It prompts for the SES sender address; the home Region defaults to
- eu-central-1 (override with AWS_REGION).
- Prerequisites
- What gets deployed
- Features
- For developers
- For admins
- API Endpoints
- Detailed deploy
- 1. Install dependencies
- 2. Build the web UI
- 3. Compile the CDK app
- 4. Bootstrap CDK
- 5. Deploy
- 6. Capture outputs
- Configuration
- Regional metering coverage (source Regions)
- Enabling additional source Regions
- Also allow (and meter) eu-west-1 and eu-west-3 as source Regions:
- How source Regions are enforced
- Post-deploy steps
- 1. Verify SES sender (sandbox)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install root deps (so the pinned CDK is available for bootstrap)

> npm ci

### Technology and requirements: Prerequisites

> **AWS account** with Bedrock

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 453,574 |
| Go | 37,316 |
| Shell | 21,943 |
| JavaScript | 8,718 |
| CSS | 6,860 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock, @aws-sdk/client-cloudformation, @aws-sdk/client-cloudwatch, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-iam, @aws-sdk/client-lambda, @aws-sdk/client-pricing, @aws-sdk/client-ses, @aws-sdk/client-sns, @aws-sdk/client-sts, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, constructs, eslint, jest
- cli/go.mod (capture: captured) — dependency clues: github.com/inconshreveable/mousetrap, github.com/spf13/cobra, github.com/spf13/pflag
- web/package.json (capture: captured) — dependency clues: @testing-library/jest-dom, @testing-library/react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, jsdom, next, react, react-dom, typescript, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-18T10:03:11Z
- Last pushed: 2026-10-03T18:38:22Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-on-bedrock)
- [README](https://github.com/aws-samples/sample-code-on-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-on-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-code-on-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
