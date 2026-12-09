# aws-samples/sample-inspector-byor-scanner

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-inspector-byor-scanner](https://github.com/aws-samples/sample-inspector-byor-scanner)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-inspector-byor-scanner/blob/main/README.md)
- README blob SHA: 44106eec68351ce4e3895e0107bcf452ab70f0ae
- README bytes captured: 13244
- README truncated at capture limit: False
- Repository ID: 1259587733
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:55:15+00:00

### Short excerpt (up to 300 words)

> npm install # JS ┌────────────────┐ EventBridge Scheduler ──┐ Node.js ≥ 22, npm See CONTRIBUTING for the

### README headings

- Inspector BYOR Scanner
- Architecture
- Repo layout
- Plugin model
- Prerequisites
- Getting started
- bootstrap CDK once per account+region
- deploy all three stacks
- Running an end-to-end scan
- The manifest is a JSON array of {image, ref[, registry]}. With no `registry`,
- the scanner resolves the `default` registry.
- Wait ~60 seconds, then look at S3:
- Cleanup
- Production deploy
- Observability
- Metrics
- Alarms
- Service Level Objectives
- Dashboard
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting started

> npm install # JS

### Architecture and design: Architecture

> ┌────────────────┐ EventBridge Scheduler ──┐

### Technology and requirements: Prerequisites

> Node.js ≥ 22, npm

### Limitations and security: Security

> See CONTRIBUTING for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 206,485 |
| Python | 131,302 |
| JavaScript | 1,701 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @nx/eslint, @nx/eslint-plugin, @nx/js, @nxlv/python, @types/node, eslint, nx, prettier, typescript
- packages/canary/package.json (capture: captured) — dependency clues: @aws-sdk/client-s3, @aws/synthetics-logger, @aws/synthetics-puppeteer, esbuild
- packages/infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @aws-sdk/client-secrets-manager, @peculiar/x509, @types/aws-lambda, @types/jest, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, reflect-metadata, ts-jest, ts-node, tsconfig-paths
- packages/scanner/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, boto3, opentelemetry-api

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-29T02:14:25Z
- Last pushed: 2026-12-04T03:15:27Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-inspector-byor-scanner)
- [README](https://github.com/aws-samples/sample-inspector-byor-scanner/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-inspector-byor-scanner/issues)
- [Releases](https://github.com/aws-samples/sample-inspector-byor-scanner/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
