# aws-samples/sample-telegram-miniapp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-telegram-miniapp](https://github.com/aws-samples/sample-telegram-miniapp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-telegram-miniapp/blob/main/README.md)
- README blob SHA: 55ec4decb467f6af1d1e7c21df92c6ff8302f1c3
- README bytes captured: 11932
- README truncated at capture limit: False
- Repository ID: 1133059492
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:49:23+00:00

### Short excerpt (up to 300 words)

> 1. Register a Telegram Compute: **AWS Lambda** Public npx --yes https://github.com/aws-samples/sample-telegram-miniapp my-app

### README headings

- Sample of Telegram Mini App and Bot on AWS serverless infrastructure
- Main goal
- Code stack:
- Table of Contents
- Quick Start
- login to AWS on your laptop:
- check prerequisites and deploy Mini App in a guided mode:
- Architecture
- Intended Use-Case
- Register new Telegram Bot
- Configure Telegram Mini App
- Scalability and Cost
- AWS Services
- Free Tier
- Troubleshooting
- Deployment Issues
- Ensure aws CLI has authenticated with your AWS account
- Ensure AWS credentials are configured
- Bootstrap CDK in your account
- Clean and rebuild
- Check for TypeScript errors
- Supported environments
- Operating Systems
- Tools
- Clean Up
- 1. Delete CDK Stacks
- This might still leave for manual deletion:
- 2. Delete Telegram Bot (optional)
- 3. Verify Cleanup
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> 1. Register a Telegram

### Architecture and design: Architecture

> Compute: **AWS Lambda** Public

### Technology and requirements: check prerequisites and deploy Mini App in a guided mode:

> npx --yes https://github.com/aws-samples/sample-telegram-miniapp my-app

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 319,689 |
| JavaScript | 44,475 |
| CSS | 371 |
| Shell | 80 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @clack/prompts, cross-spawn, grammy, picocolors, pnpm, yaml
- bot/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-bedrock-runtime, @core/constants, @core/tools, @core/vault, @grammyjs/files, @types/aws-lambda, @types/node, esbuild, grammy, tsx, typescript
- core/constants/package.json (capture: captured) — dependency clues: @core/tools, @core/types, @types/node, tsup, tsx, typescript, yaml
- core/db/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @core/constants, @core/tools, @types/node, typescript
- core/session/package.json (capture: captured) — dependency clues: @aws-lambda-powertools/logger, @core/constants, @core/db, @core/tools, @core/vault, @tma.js/types, @types/node, cookie, typescript
- core/tools/package.json (capture: captured) — dependency clues: @core/types, @types/node, tsup

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 1
- Last updated: 2026-05-13T00:55:38Z
- Last pushed: 2026-06-22T07:26:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-telegram-miniapp)
- [README](https://github.com/aws-samples/sample-telegram-miniapp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-telegram-miniapp/issues)
- [Releases](https://github.com/aws-samples/sample-telegram-miniapp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
