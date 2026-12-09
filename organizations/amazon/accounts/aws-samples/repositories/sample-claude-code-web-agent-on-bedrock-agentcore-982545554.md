# aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore](https://github.com/aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 4475f838df063d0cdcf0dfb4dda669187c9454a3
- README bytes captured: 13586
- README truncated at capture limit: False
- Repository ID: 982545554
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:42:24+00:00

### Short excerpt (up to 300 words)

> This solution provides a curl -LsSf https://astral.sh/uv/install.sh | This solution provides a AWS CLI configured with Each user gets a

### README headings

- Claude Code Web Agent on Bedrock AgentCore
- Architecture Overview
- Key Components
- Deployment
- Prerequisites
- Step 1: Configure Deployment
- Step 2: Build and Push Docker Image
- Step 3: Deploy AgentCore Runtime
- Step 4: Deploy Amplify Frontend
- Step 5: Update GitHub OAuth App
- Complete Deployment
- Key Features
- Authentication
- GitHub Integration
- Workspace Management
- Agent Capabilities
- Model Support
- Security Model
- The AgentCore JWT authorizer is required
- User identity comes only from the token
- Per-user S3 isolation
- Known limitations
- Local Development
- Prerequisites
- Setup
- Install uv
- Install dependencies
- Start the backend server
- In another terminal, start the web client
- Development Tools

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> This solution provides a

### Getting started and usage: Install uv

> curl -LsSf https://astral.sh/uv/install.sh |

### Architecture and design: Architecture Overview

> This solution provides a

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Known limitations

> Each user gets a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 421,113 |
| JavaScript | 328,357 |
| CSS | 89,968 |
| Shell | 67,704 |
| HTML | 4,903 |
| Dockerfile | 580 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: awscli, boto3, claude-agent-sdk, fastapi, httpx, langfuse, litellm, pexpect, pip, pyjwt, s5cmd, uvicorn
- deploy/Dockerfile (capture: captured)
- web_client/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @codemirror/autocomplete, @codemirror/commands, @codemirror/lang-css, @codemirror/lang-html, @codemirror/lang-javascript, @codemirror/lang-json, @codemirror/lang-markdown, @codemirror/lang-python, @codemirror/language, @codemirror/search, @codemirror/state, @codemirror/view, @vitejs/plugin-react, aws-amplify, codemirror, highlight.js, lucide-react, react, react-dom

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 66
- Forks at capture: 16
- Last updated: 2026-12-04T16:54:17Z
- Last pushed: 2026-11-07T07:00:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-claude-code-web-agent-on-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
