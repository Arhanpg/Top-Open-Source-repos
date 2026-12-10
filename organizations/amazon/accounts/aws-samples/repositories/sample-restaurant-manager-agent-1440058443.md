# aws-samples/sample-restaurant-manager-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-restaurant-manager-agent](https://github.com/aws-samples/sample-restaurant-manager-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-restaurant-manager-agent/blob/main/README.md)
- README blob SHA: 09723812090916a3e8fd8b7f7fe9214f687b747d
- README bytes captured: 76542
- README truncated at capture limit: False
- Repository ID: 1440058443
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:19:37+00:00

### Short excerpt (up to 300 words)

> Quick-service and full-service restaurants This Guidance uses a This deployment requires: **Amazon Security is built into

### README headings

- Guidance for Building an AI Assistant for Restaurant General Managers on AWS
- Table of Contents
- Overview
- Architecture overview
- AWS services used
- Cost
- Architecture detail
- Core principles
- 1. Outbound-only connectivity
- 2. Per-store isolation
- 3. Tool abstraction via MCP
- 4. Managed agent orchestration
- 5. Protocol-level resilience and graceful degradation
- 6. Security by default
- How it works: a tool invocation, end to end
- Handling large tool results (the 128 KB limit)
- Store-side detail
- Beyond request/response: proactive alerting and voice
- Agent-initiated proactive alerting
- Voice edge (Amazon Nova Sonic)
- A non-obvious pattern: not every tool should be the agent's to call
- Applicability beyond restaurants
- Swappable options
- Transport: AWS IoT Core (primary) or Amazon MQ
- Agent runtime: Managed Harness (primary), durable functions, or container runtime
- Correlation and offline state: in-process round-trip or event-driven relay
- Prerequisites
- Operating system
- Third-party tools
- AWS account requirements

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Quick-service and full-service restaurants

### Architecture and design: Architecture overview

> This Guidance uses a

### Technology and requirements: AWS account requirements

> This deployment requires: **Amazon

### Limitations and security: 6. Security by default

> Security is built into

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,192,732 |
| JavaScript | 187,644 |
| Shell | 47,932 |
| HTML | 360 |
| CSS | 23 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aiomqtt, aws-sdk-bedrock-runtime, awsiotsdk, boto3, diagrams, fastapi, httpx, hypothesis, mcp, pydantic, pytest, pytest-asyncio, pytest-cov, python-dotenv, uvicorn, websockets
- frontend/package.json (capture: captured) — dependency clues: @eslint/js, @tailwindcss/vite, @testing-library/jest-dom, @testing-library/react, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, jsdom, react, react-dom, react-router-dom, tailwindcss, vite, vitest
- infra/cloud-tool-relay/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- infra/harness-agent/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- infra/iot-core-broker/requirements.txt (capture: captured) — dependency clues: boto3
- infra/proactive-alerting/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-11-02T16:58:22Z
- Last pushed: 2026-12-01T09:12:30Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-restaurant-manager-agent)
- [README](https://github.com/aws-samples/sample-restaurant-manager-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-restaurant-manager-agent/issues)
- [Releases](https://github.com/aws-samples/sample-restaurant-manager-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
