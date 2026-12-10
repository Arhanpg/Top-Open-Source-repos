# aws-samples/sample-security-review-assistant

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-security-review-assistant](https://github.com/aws-samples/sample-security-review-assistant)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-security-review-assistant/blob/main/README.md)
- README blob SHA: b5c6269f36940d6f051565bae1e90d23feeaf66d
- README bytes captured: 23786
- README truncated at capture limit: False
- Repository ID: 1252326269
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:11:12+00:00

### Short excerpt (up to 300 words)

> The DSR Agent is **Secure Authentication**: Amazon Cognito **Purpose**: AWS architecture diagram AWS Account with appropriate **Purpose**: Automated Security Helper

### README headings

- DSR Agent - Deliverable Security Review Assistant
- Overview
- Key Capabilities
- Tools and Services Used
- Core Technologies
- Amazon Bedrock AgentCore Runtime
- Strands Agent Framework
- Model Context Protocol (MCP)
- AWS Services
- Frontend Technologies
- Agents
- Agent Architecture
- 1. **Architecture Assessment Agent** (`agents/architecture_agent.py`)
- 2. **Code Service Mapping Agent** (`agents/code_mapping_agent.py`)
- 3. **ASH Security Agent** (`agents/ash_agent.py`)
- 4. **DSR Compliance Agent** (`agents/dsr_agent.py`)
- AgentCore Runtime Orchestrator (`agent_main.py`)
- Agent Workflow Patterns
- Pattern 1: ASH Security Scan Only
- Pattern 2: Architecture + Code Comparison
- Pattern 3: Full Analysis Pipeline
- Agent Communication Flow
- Agent Tools Integration
- Strands Framework Tools
- Model Context Protocol (MCP) Integration
- Custom Tools: ASH Scanner (`agents/ash_agent.py`)
- Agent State Management
- Agent Performance Characteristics
- Setup Instructions
- Prerequisites

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The DSR Agent is

### Features and capabilities: Key Features

> **Secure Authentication**: Amazon Cognito

### Architecture and design: 1. **Architecture Assessment Agent** (`agents/architecture_agent.py`)

> **Purpose**: AWS architecture diagram

### Technology and requirements: Prerequisites

> AWS Account with appropriate

### Limitations and security: 3. **ASH Security Agent** (`agents/ash_agent.py`)

> **Purpose**: Automated Security Helper

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 66,486 |
| Shell | 13,023 |
| Dockerfile | 1,834 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/Dockerfile (capture: captured)
- frontend/requirements.txt (capture: captured) — dependency clues: Authlib, Pillow, boto3, requests, streamlit
- backend/agentcore_deployment/Dockerfile (capture: captured)
- backend/agentcore_deployment/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, click, mcp, python-dotenv, pyyaml, requests, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-09-18T21:40:16Z
- Last pushed: 2026-07-21T19:36:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-security-review-assistant)
- [README](https://github.com/aws-samples/sample-security-review-assistant/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-security-review-assistant/issues)
- [Releases](https://github.com/aws-samples/sample-security-review-assistant/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
