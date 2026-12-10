# aws-samples/sample-prism-dashboard

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-prism-dashboard](https://github.com/aws-samples/sample-prism-dashboard)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-prism-dashboard/blob/main/README.md)
- README blob SHA: cb193e74e7c9b75733d0172bbfb2627928431b1e
- README bytes captured: 24865
- README truncated at capture limit: False
- Repository ID: 1312004205
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:28:37+00:00

### Short excerpt (up to 300 words)

> **codeburn OTLP ingestion (recommended cd cdk && npm Node.js 22+ (20.19+ minimum, This project implements multiple

### README headings

- Prism Dashboard
- Features
- Architecture
- Prerequisites
- Quick Start
- Clone the repo
- Install dependencies
- Install Python Lambda dependencies (required for GitHub App JWT auth)
- Configure your environment
- Edit cdk/configs/env.ts with your AWS account ID, region, and Cognito domain prefix
- Set initialAdminEmail to lock down the first admin user:
- initialAdminEmail: 'your-admin@example.com',
- Build and deploy
- Configuration
- Post-Deploy Setup
- IAM Identity Center SSO (Optional)
- Data Source OAuth Setup
- codeburn Setup (AI usage telemetry — recommended)
- One-time: fetch the discovery doc and log in (opens a browser, PKCE — no secrets stored)
- Push usage (repeat any time; already-sent spans are deduplicated server-side)
- DORA Configuration
- Application Setup
- Dashboard Pages
- Data Source Plugins
- Adding a New Data Source
- ETL Pipeline
- Security
- Project Structure
- DynamoDB Tables
- CSV Schema

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **codeburn OTLP ingestion (recommended

### Getting started and usage: Install dependencies

> cd cdk && npm

### Technology and requirements: Prerequisites

> Node.js 22+ (20.19+ minimum,

### Limitations and security: Security

> This project implements multiple

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 388,323 |
| TypeScript | 249,467 |
| JavaScript | 1,801 |
| HTML | 301 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, ts-jest, ts-node, typescript
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/auth, @cloudscape-design/components, @cloudscape-design/components-themeable, @cloudscape-design/global-styles, @types/react, @types/react-dom, @vitejs/plugin-react, aws-amplify, react, react-dom, react-transition-group, typescript, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-09-17T19:48:50Z
- Last pushed: 2026-10-24T09:12:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-prism-dashboard)
- [README](https://github.com/aws-samples/sample-prism-dashboard/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-prism-dashboard/issues)
- [Releases](https://github.com/aws-samples/sample-prism-dashboard/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
