# aws-samples/sample-devops-agent-synthetic-canary

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-devops-agent-synthetic-canary](https://github.com/aws-samples/sample-devops-agent-synthetic-canary)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-devops-agent-synthetic-canary/blob/main/README.md)
- README blob SHA: 55cb41e414fe06f84e1d199cdec10eedf920a8bc
- README bytes captured: 31473
- README truncated at capture limit: False
- Repository ID: 1381846464
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:19:13+00:00

### Short excerpt (up to 300 words)

> npm install npm test **Alarm events always go *Editable source: docs/diagrams/architecture.drawio —

### README headings

- Automated Triage: CloudWatch Synthetics to AWS DevOps Agent
- Use case details
- Prerequisites
- How it flows
- Why this exists
- Seeing it work
- Interacting with an in-progress investigation
- What's in this repo
- Quick start
- Getting a DevOps Agent webhook URL + HMAC secret
- Configuring the UX canary's journey
- Beyond page loads: checking the write/transactional path with `steps`
- Reducing false positives with `maxRetries`
- Repeated notification for sustained alarms
- Trying it against a real app: `one-observability-demo`
- Design notes
- Security
- Security controls implemented
- Code scanning
- Shared responsibility
- Production hardening
- Disclaimer
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> npm install npm test

### Architecture and design: Design notes

> **Alarm events always go

### Technology and requirements: Prerequisites

> *Editable source: docs/diagrams/architecture.drawio —

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 128,529 |
| JavaScript | 21,121 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudwatch, @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-secrets-manager, @aws-sdk/client-sns, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb, @types/jest, @types/node, @types/source-map-support, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, jest, source-map-support, ts-jest, ts-node, typescript
- src/lambda/repeat-notification-node/package.json (capture: captured) — dependency clues: @aws-sdk/client-cloudwatch, @aws-sdk/client-eventbridge
- src/lambda/webhook-node/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-secrets-manager, @aws-sdk/client-sns, @aws-sdk/lib-dynamodb
- src/canaries/health/nodejs/node_modules/package.json (capture: captured) — dependency clues: @aws-sdk/client-secrets-manager, @aws-sdk/client-ssm
- src/canaries/ux/nodejs/node_modules/package.json (capture: captured) — dependency clues: @aws-sdk/client-ssm

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-28T06:01:11Z
- Last pushed: 2026-10-17T13:52:31Z
- Topics: aws-devops-agent, cloudwatch-synthetics, cloudwatch-synthetics-canaries, observability

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-devops-agent-synthetic-canary)
- [README](https://github.com/aws-samples/sample-devops-agent-synthetic-canary/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-devops-agent-synthetic-canary/issues)
- [Releases](https://github.com/aws-samples/sample-devops-agent-synthetic-canary/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
