# aws-samples/sample-agentic-form-filling

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-form-filling](https://github.com/aws-samples/sample-agentic-form-filling)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-form-filling/blob/main/README.md)
- README blob SHA: a50c759fb14da9c51af92c50e6d1816e5ce12983
- README bytes captured: 18253
- README truncated at capture limit: False
- Repository ID: 1135605060
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

  AI-powered browser automation agent that autonomously completes web forms using Amazon Bedrock models and Playwright. Demonstrates agentic workflows with episodic memory, accessibility tree analysis, and semantic element discovery.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:14:22+00:00

### Short excerpt (up to 300 words)

> This project demonstrates an uv sync graph TB subgraph "Agent" Python 3.11+ uv package

### README headings

- Airline Check-In AI Agent
- Overview
- Architecture
- Data Flow
- Project Structure
- Key Components
- EnhancedLocalChromiumBrowser
- ImageFilteringConversationManager
- AgentCore Episodic Memory
- Accessibility Tree Extraction
- Setup
- Prerequisites
- Installation
- Install dependencies
- Install Playwright browsers
- Configuration
- Usage
- CloudFront Signed Cookies (For Private Test Websites)
- 1. Deploy test websites (generates RSA key pair and deploys CDK stack)
- 2. Store private key in AWS Secrets Manager (for AgentCore deployment)
- 3. Add outputs to your .env files:
- CLOUDFRONT_KEY_PAIR_ID=<from CDK output>
- CLOUDFRONT_SECRET_NAME=airline-demo/cloudfront-private-key  # (default)
- Setup AgentCore Memory (One-time)
- Create episodic memory store (with automatic rollback on failure)
- Add the output AGENTCORE_MEMORY_ID to your .env files
- Recreate memory (delete existing first)
- Clean up all memory resources (IAM role, memory store)
- Run Local Agent
- 1. Start the test website server

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project demonstrates an

### Getting started and usage: Install dependencies

> uv sync

### Architecture and design: Architecture

> graph TB subgraph "Agent"

### Technology and requirements: Prerequisites

> Python 3.11+ uv package

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 244,161 |
| JavaScript | 168,846 |
| HTML | 84,971 |
| CSS | 79,058 |
| Shell | 4,639 |
| Dockerfile | 1,197 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: PyYAML, aws-opentelemetry-distro, bedrock-agentcore, boto3, cryptography, fastapi, nest-asyncio, numpy, pillow, playwright, pydantic, strands-agents, strands-agents-tools, uvicorn
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-09-19T18:32:20Z
- Last pushed: 2026-04-15T21:25:22Z
- Topics: ai-agents, amazon-bedrock, aws, browser-automation, demo, generative-ai, llm, playwright, python, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-form-filling)
- [README](https://github.com/aws-samples/sample-agentic-form-filling/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-form-filling/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-form-filling/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
