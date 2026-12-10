# aws-samples/sample-prechat-ai

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-prechat-ai](https://github.com/aws-samples/sample-prechat-ai)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-prechat-ai/blob/main/README.md)
- README blob SHA: 46da25db6cea1f151e14c76c891139ee9c6f76d2
- README bytes captured: 11295
- README truncated at capture limit: False
- Repository ID: 1051795241
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PreChat is an AI chatbot sample that replaces traditional pre-meeting surveys with conversational data collection using Amazon Bedrock AgentCore

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:22:38+00:00

### Short excerpt (up to 300 words)

> PreChat replaces traditional form-based **Conversational Consultation**: Strands SDK yarn install ┌─────────────────┐ ┌──────────────────┐ ┌──────────────────────────┐ │ Node.js v20.18.1+, Yarn v1.22.22+ Lambda runs in VPC

### README headings

- PreChat: AI-Powered Pre-Consultation System on AWS
- Overview
- Key Features
- Website Sections After Deployment
- Architecture
- Project Structure
- Tech Stack
- Quick Start
- Prerequisites
- Deployment
- 1. Install dependencies
- 2. Full deploy (agents → SAM → frontend)
- Defaults: default / dev / ap-northeast-2 / (REGION) / mte-prechat
- Post-Deployment
- Development
- Frontend dev server (port 5173)
- Lint all
- Test all (Vitest, single run)
- SAM backend build
- Translation management
- Redeployment Scope
- AI Agents
- Data Model
- DynamoDB Tables
- Security
- Workflow
- License
- Documentation
- Contact

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> PreChat replaces traditional form-based

### Features and capabilities: Key Features

> **Conversational Consultation**: Strands SDK

### Getting started and usage: 1. Install dependencies

> yarn install

### Architecture and design: Architecture

> ┌─────────────────┐ ┌──────────────────┐ ┌──────────────────────────┐ │

### Technology and requirements: Prerequisites

> Node.js v20.18.1+, Yarn v1.22.22+

### Limitations and security: Security

> Lambda runs in VPC

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 902,418 |
| Python | 559,837 |
| HTML | 129,870 |
| JavaScript | 34,118 |
| CSS | 13,401 |
| Shell | 10,641 |
| Makefile | 9,724 |
| Dockerfile | 1,801 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- package.json (capture: captured) — dependency clues: @cloudscape-design/component-toolkit, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, concurrently, eslint, eslint-config-prettier, eslint-plugin-prettier, prettier, typescript
- packages/web-app/package.json (capture: captured) — dependency clues: @cloudscape-design/chat-components, @cloudscape-design/code-view, @cloudscape-design/component-toolkit, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/dompurify, @types/qrcode, @types/react, @types/react-dom, @vitejs/plugin-react, axios, dompurify, fast-check, jsdom, qrcode
- packages/backend/shared/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, boto3, botocore, hypothesis, markdownify, moto, requests
- packages/strands-agents/consultation-agent/Dockerfile (capture: captured)
- packages/strands-agents/consultation-agent/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, hypothesis, mcp, pytest, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-05-12T12:54:25Z
- Last pushed: 2026-05-12T13:04:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-prechat-ai)
- [README](https://github.com/aws-samples/sample-prechat-ai/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-prechat-ai/issues)
- [Releases](https://github.com/aws-samples/sample-prechat-ai/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
