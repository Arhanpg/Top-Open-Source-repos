# aws-samples/sample-voice-and-chat-hotel-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-voice-and-chat-hotel-assistant](https://github.com/aws-samples/sample-voice-and-chat-hotel-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-voice-and-chat-hotel-assistant/blob/main/README.md)
- README blob SHA: 48e33722b802a17611f92992f69d331077364bb3
- README bytes captured: 25927
- README truncated at capture limit: False
- Repository ID: 1196516065
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A real-time conversational AI platform built on AWS with Amazon Bedrock Nova Sonic for voice and Amazon Bedrock AgentCore Runtime for chat. While designed as a hotel guest services assistant, this platform is easily adaptable to any industry by simply changing system prompts and integrating industry-specific tools via MCP servers.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:30:34+00:00

### Short excerpt (up to 300 words)

> curl -fsSL https://get.pnpm.io/install.sh | Configure the AWS Credentials Please see the security

### README headings

- Voice and Chat Hotel Assistant
- Key Value Propositions
- Core Capabilities (Hotel Reference Implementation)
- Example
- Architecture
- Cost
- Cost estimate (500 voice calls, 500 chat conversations per month)
- Component Overview
- Backend Integration & Database - $6.78/month
- Virtual Assistant Voice (LiveKit) - $284.63/month
- Virtual Assistant Chat - $28.34/month
- Deployment and Development
- Project Structure
- Adapting to Different Industries
- Prerequisites
- Install pnpm
- Install uv
- Install required tools and versions
- Install global packages
- Activate Models in Amazon Bedrock
- Subscribe to all Anthropic models (recommended)
- Subscribe to specific Anthropic model only
- Configure LiveKit Project Secret
- Configure WhatsApp Integration (Optional)
- Prerequisites for WhatsApp Integration
- Quick Setup
- Build and Deploy
- CDK Context Variables
- Core Configuration
- WhatsApp Integration Configuration (Optional)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install pnpm

> curl -fsSL https://get.pnpm.io/install.sh |

### Technology and requirements: Prerequisites

> Configure the AWS Credentials

### Limitations and security: Security Guideline

> Please see the security

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,325,576 |
| TypeScript | 144,232 |
| JavaScript | 4,748 |
| Shell | 1,399 |
| HTML | 550 |
| TeX | 320 |
| CSS | 193 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/global-styles, @eslint/js, @nx/eslint, @nx/vite, @nx/workspace, @tanstack/react-query, @tanstack/react-router, @tanstack/router-plugin, @testing-library/jest-dom, @testing-library/react, @types/jest, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, axios, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh
- packages/chatbot-messaging-backend/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, boto3, pydantic
- packages/demo/package.json (capture: captured) — dependency clues: @testing-library/jest-dom, @testing-library/react, @testing-library/user-event
- packages/hotel-pms-simulation/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, boto3, fastmcp, httpx, mcp, mypy, pg8000, pydantic, pytest, pytest-asyncio, pytest-cov, python-json-logger, ruff, scramp, urllib3
- packages/infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-aws-bedrock-agentcore-alpha, aws-cdk-aws-lambda-python-alpha, aws-cdk-lib, boto3, cdk_nag, cdklabs-generative-ai-cdk-constructs, constructs
- packages/virtual-assistant/pyproject.toml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 19
- Forks at capture: 1
- Last updated: 2026-12-01T00:54:37Z
- Last pushed: 2026-07-10T23:22:02Z
- Topics: agentcore, agentic-ai, aws, virtual-assistant

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-voice-and-chat-hotel-assistant)
- [README](https://github.com/aws-samples/sample-voice-and-chat-hotel-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-voice-and-chat-hotel-assistant/issues)
- [Releases](https://github.com/aws-samples/sample-voice-and-chat-hotel-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
