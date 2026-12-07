# aws-samples/sample-agentcore-memory-openclaw

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-memory-openclaw](https://github.com/aws-samples/sample-agentcore-memory-openclaw)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-memory-openclaw/blob/main/README.md)
- README blob SHA: 76db8c7ad1b1ba9e6c61e0687cd1544ec0a12278
- README bytes captured: 18853
- README truncated at capture limit: False
- Repository ID: 1310336391
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Serverless Telegram AI assistant on Amazon Bedrock AgentCore Runtime + Memory (OpenClaw agent): cross-session memory, vision recognition, and proactive EventBridge reminders.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:21:34+00:00

### Short excerpt (up to 300 words)

> The deploy script validates Sprout connects Telegram to An **AWS account** with

### README headings

- 🌱 Sprout — A Gardening Assistant That Remembers
- Deploying
- Why Telegram (and why it's cheap)
- Architecture
- Two ways facts reach memory
- Querying custom metadata
- "which beds have basil?" — CONTAINS on the plants STRINGLIST, pushed down
- A note on redundancy
- Estimated Monthly Cost
- Model cost breakdown
- Prerequisites
- Quick Start
- 1. Clone the repository
- 2. Create your local config from the template and fill in your values
- Open .env and set at least TELEGRAM_BOT_TOKEN (from BotFather). The other
- values have sensible defaults — see the comments in .env.example.
- NOTE: .env holds your bot token and is gitignored — never commit it.
- 3. Deploy — the script loads .env automatically
- Example: override the stack name and budget for one run
- Deploying the template directly
- Stack Parameters
- Community Skills
- Mirroring base images to internal ECR
- Automatic (deploy script)
- Manual (one-time mirror)
- Mirror the base images and capture the resolved ECR registry
- Build against the mirrored base images
- Project Layout
- Developer setup (one-time)
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> The deploy script validates

### Architecture and design: Architecture

> Sprout connects Telegram to

### Technology and requirements: Prerequisites

> An **AWS account** with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 344,714 |
| Shell | 37,334 |
| Dockerfile | 6,108 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-container/Dockerfile (capture: captured)
- agent-container/requirements.txt (capture: captured) — dependency clues: boto3, requests
- telegram-webhook/requirements.txt (capture: captured) — dependency clues: boto3, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 8
- Forks at capture: 1
- Last updated: 2026-10-27T17:55:00Z
- Last pushed: 2026-10-08T15:58:44Z
- Topics: agentcore-memory, agentcore-runtime, aws-sample, bedrock, cloudformation-template, event-bridge, open-claw, telegrambot

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-memory-openclaw)
- [README](https://github.com/aws-samples/sample-agentcore-memory-openclaw/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-memory-openclaw/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-memory-openclaw/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
