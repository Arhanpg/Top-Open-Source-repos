# aws-samples/sample-trailwatch

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-trailwatch](https://github.com/aws-samples/sample-trailwatch)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-trailwatch/blob/main/README.md)
- README blob SHA: 21cb5b46c3b3e6ec3ce4ebbd1bfba9ec1e75478c
- README bytes captured: 26724
- README truncated at capture limit: False
- Repository ID: 1238905321
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:05:46+00:00

### Short excerpt (up to 300 words)

> 1. **Downloads** CloudTrail logs make install Browser (:7070) → Go **EC2 Instance**: Amazon Linux Self-hosted security analytics tool

### README headings

- CloudTrail Security Insights
- Quick Start (Amazon Linux 2023)
- On a fresh EC2 instance (c7g.large or larger recommended — ARM64 Graviton)
- Accessing the UI on EC2
- Option 1 — AWS Systems Manager (SSM) port forwarding (recommended)
- Option 2 — SSH tunnel
- Option 3 — Bind to all interfaces (least preferred)
- Troubleshooting access
- What It Does
- Architecture
- Features
- Security Dashboard
- Investigation Scenarios (40+)
- Multi-Account Support
- AI-Powered Queries
- Prerequisites
- Development
- Install dependencies
- Run locally (two processes: Go API + Vite frontend with hot reload)
- → API: http://localhost:7070
- → UI:  http://localhost:5173
- Build production binary (embeds frontend)
- → ./dist/cloudtrail-analyzer
- Run tests (Go with -race, plus frontend)
- Check formatting and run go vet (run before pushing)
- Configuration
- Performance
- Infrastructure Sizing
- Multi-Architecture Support
- Build for your current platform

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> 1. **Downloads** CloudTrail logs

### Getting started and usage: Install dependencies

> make install

### Architecture and design: Architecture

> Browser (:7070) → Go

### Technology and requirements: Prerequisites

> **EC2 Instance**: Amazon Linux

### Limitations and security: CloudTrail Security Insights

> Self-hosted security analytics tool

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 645,987 |
| TypeScript | 412,656 |
| Shell | 19,724 |
| Makefile | 3,785 |
| HTML | 306 |
| CSS | 286 |
| JavaScript | 80 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/bedrock, github.com/aws/aws-sdk-go-v2/service/bedrockruntime, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/organizations, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts
- Makefile (capture: captured)
- web/package.json (capture: captured) — dependency clues: @types/json-stable-stringify, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, i18next, json-stable-stringify, lucide-react, postcss, react, react-dom, react-i18next, react-resizable-panels, recharts, tailwindcss, typescript, vite, vitest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-09-10T11:58:30Z
- Last pushed: 2026-07-27T13:06:51Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-trailwatch)
- [README](https://github.com/aws-samples/sample-trailwatch/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-trailwatch/issues)
- [Releases](https://github.com/aws-samples/sample-trailwatch/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
