# aws-samples/sample-multi-agent-business-intelligence

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-business-intelligence](https://github.com/aws-samples/sample-multi-agent-business-intelligence)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-business-intelligence/blob/main/README.md)
- README blob SHA: e8fe8530400a9aaee1d992614fef2ae6b1919333
- README bytes captured: 21111
- README truncated at capture limit: False
- Repository ID: 1205315221
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:58:04+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt The system runs 4 Python 3.11+ AWS account export BEDROCK_GUARDRAIL_ID="your-guardrail-id" export BEDROCK_GUARDRAIL_VERSION="1"

### README headings

- Multi-Agent Business Intelligence
- How It Works
- Prerequisites
- Project Structure
- Quick Start — Local
- Install dependencies
- (Recommended) Set Bedrock Guardrails — see "Security — Bedrock Guardrails" section below
- Run locally (disable telemetry noise)
- Deploy to Amazon Bedrock AgentCore
- 1. Install deployment tools
- 2. Configure and deploy
- Configure the entrypoint
- Deploy to AWS (builds container, pushes to ECR, creates runtime)
- 3. Verify the runtime is ready
- 4. Test locally before deploying (optional)
- Requires Docker/Finch/Podman
- Test with curl
- Using the CLI Client
- Run a full analysis
- Ask follow-up questions
- Single question
- Interactive chat loop
- Example Companies to Test
- Example Chat Follow-ups
- API Payload Reference
- Analyze mode
- Chat mode
- Architecture
- Security — Bedrock Guardrails
- Why Guardrails?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: How It Works

> The system runs 4

### Technology and requirements: Prerequisites

> Python 3.11+ AWS account

### Limitations and security: (Recommended) Set Bedrock Guardrails — see "Security — Bedrock Guardrails" section below

> export BEDROCK_GUARDRAIL_ID="your-guardrail-id" export BEDROCK_GUARDRAIL_VERSION="1"

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 21,200 |
| Shell | 10,214 |
| Dockerfile | 1,261 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, requests, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-05-23T17:26:34Z
- Last pushed: 2026-04-24T23:16:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-business-intelligence)
- [README](https://github.com/aws-samples/sample-multi-agent-business-intelligence/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-business-intelligence/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-business-intelligence/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
