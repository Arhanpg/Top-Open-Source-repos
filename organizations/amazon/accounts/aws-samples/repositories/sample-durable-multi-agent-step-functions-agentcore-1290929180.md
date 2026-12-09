# aws-samples/sample-durable-multi-agent-step-functions-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-durable-multi-agent-step-functions-agentcore](https://github.com/aws-samples/sample-durable-multi-agent-step-functions-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-durable-multi-agent-step-functions-agentcore/blob/main/README.md)
- README blob SHA: fc00c4289e089caca10aea610b10926f4a897f20
- README bytes captured: 14292
- README truncated at capture limit: False
- Repository ID: 1290929180
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample "Product Discovery Assistant" demonstrating how to build durable multi-agent workflows using AWS Step Functions, Amazon Bedrock AgentCore Runtime, and the Strands Agents SDK.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:35:37+00:00

### Short excerpt (up to 300 words)

> This project implements a python3 -m venv .venv The system orchestrates three Python 3.11+ AWS CLI

### README headings

- Durable Multi-Agent Workflows with AWS Step Functions and Bedrock AgentCore
- Table of Contents
- Overview
- Architecture
- How It Works
- Key Patterns Demonstrated
- Project Structure
- Prerequisites
- Cost Considerations
- Quick Start
- 1. Install Python dependencies
- 2. Create an S3 bucket for deployment artifacts
- 3. Deploy infrastructure
- 4. Run the demo
- Resume after the first pause
- 5. Run the UI locally
- Foundation Model Configuration
- Running Tests
- Unit and property tests (Python)
- UI tests
- Cleanup
- Delete the CloudFormation stack
- Wait for deletion to complete
- Delete ECR repos
- Empty and delete the S3 deployment bucket
- Unset exported environment variables
- Security Considerations
- API Gateway Authentication
- Dependency Version Pinning
- Lambda Event Logging

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project implements a

### Getting started and usage: 1. Install Python dependencies

> python3 -m venv .venv

### Architecture and design: Architecture

> The system orchestrates three

### Technology and requirements: Prerequisites

> Python 3.11+ AWS CLI

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 330,625 |
| JavaScript | 39,188 |
| Shell | 18,596 |
| CSS | 10,886 |
| HTML | 7,143 |
| Dockerfile | 773 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest, strands-agents, strands-agents-builder
- agents/Dockerfile (capture: captured)
- ui/package.json (capture: captured) — dependency clues: fast-check, jsdom, serve, vitest
- agents/requirements-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- agents/search-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents, strands-agents-builder
- agents/validation-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 14
- Forks at capture: 1
- Last updated: 2026-10-07T11:11:23Z
- Last pushed: 2026-09-11T00:50:32Z
- Topics: agentcore, agents, ai, bedrock, ml

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-durable-multi-agent-step-functions-agentcore)
- [README](https://github.com/aws-samples/sample-durable-multi-agent-step-functions-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-durable-multi-agent-step-functions-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-durable-multi-agent-step-functions-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
