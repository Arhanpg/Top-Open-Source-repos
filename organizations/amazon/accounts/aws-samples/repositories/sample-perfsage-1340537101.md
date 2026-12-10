# aws-samples/sample-perfsage

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-perfsage](https://github.com/aws-samples/sample-perfsage)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-perfsage/blob/main/README.md)
- README blob SHA: a05a34489765052412de7b0fa90b3a57f7cbca3c
- README bytes captured: 22616
- README truncated at capture limit: False
- Repository ID: 1340537101
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:09:02+00:00

### Short excerpt (up to 300 words)

> PerfSage is an AI-powered python3 -m venv .venv **AWS Requirements:** An AWS See SECURITY.md for the

### README headings

- PerfSage — AI-Powered Performance Testing Platform
- Table of Contents
- Overview
- Architecture
- Workflow
- Architecture
- End-to-End Flow
- Prerequisites
- Project Structure
- Quick Start (Full Stack)
- 1. Configure AWS Credentials
- Option A: aws configure (interactive)
- Option B: Export temporary credentials (Isengard/SSO)
- 2. Deploy All Infrastructure (one command)
- Build Lambda packages only
- Then deploy CDK stacks
- 3. Start the Frontend
- Edit .env.local with your API Gateway URL and AWS credentials
- Setting Up Each Agent Independently
- TestGen Agent (Agent 1)
- Install dependencies
- Run locally (requires AWS credentials for Bedrock)
- Test with Streamlit UI
- Executor Agent (Agent 2)
- Install
- Configure AWS credentials
- Deploy infrastructure (one-time)
- Run a test
- Check status
- Analysis Agent (Agent 3)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> PerfSage is an AI-powered

### Getting started and usage: Install dependencies

> python3 -m venv .venv

### Technology and requirements: Prerequisites

> **AWS Requirements:** An AWS

### Limitations and security: Security

> See SECURITY.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 432,076 |
| TypeScript | 92,266 |
| Shell | 24,130 |
| Makefile | 3,371 |
| CSS | 1,785 |
| JavaScript | 217 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- analysis_agent/requirements.txt (capture: captured) — dependency clues: numpy, python-dotenv, strands-agents
- executor_agent/Makefile (capture: captured)
- executor_agent/pyproject.toml (capture: captured) — dependency clues: boto3, boto3-stubs, click, docker, moto, mypy, pydantic, pytest, pytest-asyncio, pytest-cov, python-dotenv, pyyaml, rich, ruff, strands-agents, strands-agents-tools, websockets
- executor_agent/requirements.txt (capture: captured) — dependency clues: boto3, click, docker, pydantic, python-dotenv, pyyaml, rich, strands-agents, strands-agents-tools, websockets
- frontend/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-lambda, @types/node, @types/react, @types/react-dom, @types/react-syntax-highlighter, autoprefixer, eslint, eslint-config-next, next, postcss, react, react-dom, react-markdown, react-syntax-highlighter, remark-gfm, tailwindcss, typescript
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-09-09T10:03:52Z
- Last pushed: 2026-11-16T22:34:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-perfsage)
- [README](https://github.com/aws-samples/sample-perfsage/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-perfsage/issues)
- [Releases](https://github.com/aws-samples/sample-perfsage/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
