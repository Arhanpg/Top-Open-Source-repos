# aws-samples/sample-awsops

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-awsops](https://github.com/aws-samples/sample-awsops)
- Default branch: dev
- README: [Open upstream README](https://github.com/aws-samples/sample-awsops/blob/dev/README.md)
- README blob SHA: 656b40e84ab9e5420d8b3de39a4f9d9badf38053
- README bytes captured: 59758
- README truncated at capture limit: False
- Repository ID: 1346781929
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:20:25+00:00

### Short excerpt (up to 300 words)

> AWSops v2 is a **Resource inventory** -- EC2, make help # list Terraform at the exact

### README headings

- AWSops Dashboard
- English
- Overview
- Features
- AI Gateways (Amazon Bedrock AgentCore)
- Prerequisites
- Installation
- Clone the repository
- Interactive TUI: choose new/existing VPC, domain, bucket, EKS clusters
- Provision the foundation stack
- New, verified-empty DB only, from an approved host with private Aurora connectivity:
- For an existing ledger use make migrate; INTEGER ledgers need the separate BOOTSTRAP gate.
- See terraform/foundation/migrations/README.md for runtime image/env/IAM/TLS and recovery.
- Build + push web, roll ECS and wait for /api/health (reruns migrate first; any failure blocks deploy)
- After migrations: build/push the agent image and run the idempotent provisioner.
- make agentcore does not create the reader role or sync its password.
- See docs/runbooks/agent-sql-reader.md.
- After apply with workers_enabled=true: build/push the worker image
- Usage
- Configuration
- Project Structure
- Testing
- Also CI-required when docs-site/ or .github/workflows/merge-verify.yml changes:
- API Documentation
- Contributing
- License
- Contact
- 한국어
- 개요
- 주요 기능

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> AWSops v2 is a

### Features and capabilities: Features

> **Resource inventory** -- EC2,

### Getting started and usage: Usage

> make help # list

### Technology and requirements: Prerequisites

> Terraform at the exact

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 9,439,338 |
| Python | 6,344,674 |
| JavaScript | 961,574 |
| HCL | 529,334 |
| HTML | 495,791 |
| Shell | 144,362 |
| PLpgSQL | 128,260 |
| CSS | 83,117 |
| Dockerfile | 10,876 |
| Makefile | 2,801 |
| PLSQL | 302 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore-starter-toolkit
- docs-site/package.json (capture: captured) — dependency clues: @docusaurus/core, @docusaurus/faster, @docusaurus/module-type-aliases, @docusaurus/preset-classic, @docusaurus/theme-mermaid, @docusaurus/tsconfig, @docusaurus/types, @mdx-js/react, @playwright/test, clsx, playwright, pptxgenjs, prism-react-renderer, react, react-dom, tsx, typescript
- web/Dockerfile (capture: captured)
- web/package.json (capture: captured) — dependency clues: @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-bedrock-agentcore-control, @aws-sdk/client-bedrock-runtime, @aws-sdk/client-cloudtrail, @aws-sdk/client-cloudwatch, @aws-sdk/client-cloudwatch-logs, @aws-sdk/client-cost-explorer, @aws-sdk/client-direct-connect, @aws-sdk/client-ec2, @aws-sdk/client-ecr, @aws-sdk/client-eks, @aws-sdk/client-kafka, @aws-sdk/client-lambda, @aws-sdk/client-network-firewall, @aws-sdk/client-networkflowmonitor, @aws-sdk/client-pricing, @aws-sdk/client-route53resolver, @aws-sdk/client-s3, @aws-sdk/client-secrets-manager

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-18T07:30:00Z
- Last pushed: 2026-12-06T04:54:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-awsops)
- [README](https://github.com/aws-samples/sample-awsops/blob/dev/README.md)
- [Issues](https://github.com/aws-samples/sample-awsops/issues)
- [Releases](https://github.com/aws-samples/sample-awsops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
