# aws-samples/sample-proactive-health-event-impact-analyzer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-proactive-health-event-impact-analyzer](https://github.com/aws-samples/sample-proactive-health-event-impact-analyzer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-proactive-health-event-impact-analyzer/blob/main/README.md)
- README blob SHA: 9eba36bc454a7d58156cf16a37d0144b6a7284f4
- README bytes captured: 12622
- README truncated at capture limit: False
- Repository ID: 1278217384
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Automatically assess AWS Health event impact using AWS DevOps Agent. Analyzes application topology to determine blast radius, identifies affected teams from resource tags, and routes notifications through team-specific channels (email, Slack, MS Teams, Jira) with OpsCenter integration.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:31:26+00:00

### Short excerpt (up to 300 words)

> When AWS Health publishes AWS Health → EventBridge AWS account with permissions See CONTRIBUTING for more

### README headings

- Use AWS DevOps Agent to triage and route AWS Health event impact
- Overview
- At a Glance
- Architecture
- Prerequisites
- Deployment
- Setup Wizard (Recommended)
- Cleanup
- Manual CDK Deployment
- Configuration
- Team Notification Routing
- Bash
- PowerShell (Windows)
- Default Routing (No Configuration Required)
- DevOps Agent Custom Skill
- Jira Integration
- Multi-Account Organizations
- Notification Channels
- How It Works
- Estimated Cost
- Project Structure
- Testing
- Unit Tests
- End-to-End Testing
- Find your Event Router Lambda name
- Inject a test Health event
- Available Test Events
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> When AWS Health publishes

### Architecture and design: Architecture

> AWS Health → EventBridge

### Technology and requirements: Prerequisites

> AWS account with permissions

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 376,587 |
| PowerShell | 2,581 |
| Shell | 2,300 |
| JavaScript | 1,161 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- scripts/package.json (capture: captured) — dependency clues: @types/node
- infrastructure/cdk/package.json (capture: captured) — dependency clues: @aws-sdk/client-devops-agent, @aws-sdk/client-ssm, @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, fast-check, jest, source-map-support, ts-jest, ts-node, typescript
- infrastructure/cdk/lambda/default-contact-resolver/package.json (capture: captured) — dependency clues: @aws-sdk/client-account
- infrastructure/cdk/lambda/event-router/package.json (capture: captured) — dependency clues: @aws-sdk/client-sfn, @types/aws-lambda, esbuild, typescript
- infrastructure/cdk/lambda/investigation-callback/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-sfn, @types/aws-lambda, esbuild, typescript
- infrastructure/cdk/lambda/investigation-trigger/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-ssm, @types/aws-lambda, esbuild, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-08-31T19:22:00Z
- Last pushed: 2026-08-31T19:20:39Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-proactive-health-event-impact-analyzer)
- [README](https://github.com/aws-samples/sample-proactive-health-event-impact-analyzer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-proactive-health-event-impact-analyzer/issues)
- [Releases](https://github.com/aws-samples/sample-proactive-health-event-impact-analyzer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
