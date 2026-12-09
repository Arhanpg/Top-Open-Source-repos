# aws-samples/sample-billing-transfer-workflow-automation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-billing-transfer-workflow-automation](https://github.com/aws-samples/sample-billing-transfer-workflow-automation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-billing-transfer-workflow-automation/blob/main/README.md)
- README blob SHA: 7a1954a400b8318bef3cc8239366e9cc60f7adf7
- README bytes captured: 26003
- README truncated at capture limit: False
- Repository ID: 1250522842
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Automate AWS billing transfer workflows — CUR exports, pro forma gap remediation, per-customer reports, and multi-account management from a single portal.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T20:58:48+00:00

### Short excerpt (up to 300 words)

> **Margin Analysis** — Per-account git clone <repository-url> cd ┌─────────────────────────────────────────────────────────────────────┐ │ React Frontend Node.js >= 20 (we pnpm nx run @billing-partner-portal/infra:checkov

### README headings

- Billing Transfer Automation Portal
- The Problem
- Architecture
- Multi-Account Support
- Tech Stack
- Tools & Frameworks
- Features
- Dashboard (`/`)
- Billing Transfer Overview (`/partner-dashboard`)
- Pro Forma Gap Analysis (`/gap-analysis`)
- CUR Export Manager (`/cur-manager`)
- Customer Reports (`/customer-reports`)
- Billing Assistant (`/chat`)
- Projects
- Getting Started
- Prerequisites
- AWS Permissions
- Deployment
- Step 1: Install Dependencies
- Step 2: Configure Environment
- Step 3: Build
- Step 4: Bootstrap CDK (First Time Only)
- Step 5: Deploy Infrastructure
- Step 6: Register Bill-Receiver Accounts (Multi-Account Setup)
- Step 7: Create Users
- Step 8: Create CUR Exports and Run Crawler
- Deploy via EC2 (no local toolchain required)
- Step 1: Upload zip to S3
- Step 2: Launch deploy instance
- Step 3: Connect and deploy

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Billing Transfer Overview (`/partner-dashboard`)

> **Margin Analysis** — Per-account

### Getting started and usage: Step 1: Install Dependencies

> git clone <repository-url> cd

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ React Frontend

### Technology and requirements: Prerequisites

> Node.js >= 20 (we

### Limitations and security: Run Checkov security scan

> pnpm nx run @billing-partner-portal/infra:checkov

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 253,555 |
| Python | 138,216 |
| JavaScript | 12,469 |
| Shell | 1,358 |
| HTML | 696 |
| Dockerfile | 565 |
| CSS | 173 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- package.json (capture: captured) — dependency clues: @aws/nx-plugin, @cloudscape-design/board-components, @cloudscape-design/components, @cloudscape-design/global-styles, @eslint/js, @nx/eslint, @nx/eslint-plugin, @nx/js, @nx/react, @nx/vite, @nx/vitest, @nx/web, @nx/workspace, @nxlv/python, @smithy/types, @swc-node/register, @swc/cli, @swc/core, @swc/helpers, @tailwindcss/vite
- pyproject.toml (capture: captured) — dependency clues: billing_partner_portal.agents, billing_partner_portal.billing_api
- packages/agents/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, mcp, strands-agents, strands-agents-tools, uvicorn
- packages/billing_api/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, billing_partner_portal.agents, boto3, fastapi, python-dotenv, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-08-28T08:08:48Z
- Last pushed: 2026-08-06T23:49:03Z
- Topics: amazon-bedrock, aws, billing-transfer, channel-management, finops

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-billing-transfer-workflow-automation)
- [README](https://github.com/aws-samples/sample-billing-transfer-workflow-automation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-billing-transfer-workflow-automation/issues)
- [Releases](https://github.com/aws-samples/sample-billing-transfer-workflow-automation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
