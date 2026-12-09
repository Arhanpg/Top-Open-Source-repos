# aws-samples/sample-bedrock-wickr-bot

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-wickr-bot](https://github.com/aws-samples/sample-bedrock-wickr-bot)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-wickr-bot/blob/main/README.md)
- README blob SHA: 34bb41737ab9912dd54dcd32fd2926a039993514
- README bytes captured: 5643
- README truncated at capture limit: False
- Repository ID: 948678577
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:56:48+00:00

### Short excerpt (up to 300 words)

> From the root directory Node.js 20 or later See CONTRIBUTING for more

### README headings

- Wickr Bedrock Bot
- Project Structure
- Getting Started
- Prerequisites
- Configuration
- The AWS account ID where resources will be deployed
- The AWS region where resources will be deployed
- Flag to indicate if this is a development environment
- This will disable VPC flow logs, allow remote access to ECS containers for debugging, and
- set the retention policy on infrastructure resources to DESTROY for easy clean up
- (optional) ID of an existing VPC to use for ECS Fargate
- delete this if you want a new VPC to be created automatically
- The ARN of the AWS Secrets Manager Secret containing the bot username and password
- AWS Wickr Setup
- Enable Bedrock Model Access
- Install Dependencies
- Deployment
- Usage
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Dependencies

> From the root directory

### Technology and requirements: Prerequisites

> Node.js 20 or later

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 19,030 |
| Shell | 2,298 |
| Dockerfile | 1,097 |
| JavaScript | 1,062 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @types/jest, @types/js-yaml, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, js-yaml, ts-jest, ts-node, typescript
- bot/Dockerfile (capture: captured)
- bot/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, @types/node, @types/winston, copyfiles, ts-node, typescript, winston
- bot/src/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-runtime, body-parser, dotenv, express, fs, helmet, prompt, wickrio-bot-api, winston

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-06-25T05:56:48Z
- Last pushed: 2026-01-23T16:06:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-wickr-bot)
- [README](https://github.com/aws-samples/sample-bedrock-wickr-bot/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-wickr-bot/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-wickr-bot/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
