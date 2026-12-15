# aws-samples/sample-conversational-commerce-openclaw-eum

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-conversational-commerce-openclaw-eum](https://github.com/aws-samples/sample-conversational-commerce-openclaw-eum)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-conversational-commerce-openclaw-eum/blob/main/README.md)
- README blob SHA: cd5ac6cd55e187c76d7bdb4e92adb5b22d72bf4f
- README bytes captured: 14459
- README truncated at capture limit: False
- Repository ID: 1253885622
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-15T08:44:36+00:00

### Short excerpt (up to 300 words)

> **Order via WhatsApp** -- Two AI models, two AWS CLI configured with

### README headings

- sample-conversational-commerce-openclaw-eum
- How it works
- Services used
- Demo walkthrough
- Step 1: Place an order
- Step 2: Receive order confirmation
- Step 3: Low stock alert on Telegram
- Step 4: Customer gives negative feedback
- Step 5: Seller sends refund via Telegram
- Step 6: Check the admin dashboard
- Other features
- Project structure
- Working with an AI Coding Assistant
- Recommended setup
- Security
- Public and protected routes
- Getting the admin token
- Signing in to the admin dashboard
- Calling protected routes from the CLI
- Production hardening
- Deployment
- Prerequisites
- Deploy
- Copy the context template and fill in your values
- Edit cdk/cdk.context.json with your Telegram bot token, seller chat ID,
- WhatsApp phone number ID, WABA ID, and SES sender email
- Destroy
- Post-deploy setup (one-time)
- Verify the deployment
- Grab outputs from the CDK deploy (or run: cd cdk && npx cdk deploy 2>&1 | grep ClawBoutiqueStack)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Other features

> **Order via WhatsApp** --

### Architecture and design: How it works

> Two AI models, two

### Technology and requirements: Prerequisites

> AWS CLI configured with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 300,882 |
| JavaScript | 82,996 |
| HTML | 81,870 |
| TypeScript | 78,330 |
| Shell | 53,749 |
| Dockerfile | 932 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @playwright/test
- cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/lambda-layer-kubectl-v37, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- agents/buyer-agent/Dockerfile (capture: captured)
- agents/buyer-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, fastapi, strands-agents, strands-agents-tools, uvicorn
- docker/openclaw/Dockerfile (capture: captured)
- lambda/db-initializer/requirements.txt (capture: captured) — dependency clues: pymysql

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-10-16T09:28:11Z
- Last pushed: 2026-12-10T02:30:15Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-conversational-commerce-openclaw-eum)
- [README](https://github.com/aws-samples/sample-conversational-commerce-openclaw-eum/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-conversational-commerce-openclaw-eum/issues)
- [Releases](https://github.com/aws-samples/sample-conversational-commerce-openclaw-eum/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
