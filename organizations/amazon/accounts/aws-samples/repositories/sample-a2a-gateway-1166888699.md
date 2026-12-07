# aws-samples/sample-a2a-gateway

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-a2a-gateway](https://github.com/aws-samples/sample-a2a-gateway)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-a2a-gateway/blob/main/README.md)
- README blob SHA: 35b455a0ab89fe069ce566fbf8030c8e51f9b901
- README bytes captured: 30191
- README truncated at capture limit: False
- Repository ID: 1166888699
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:08:22+00:00

### Short excerpt (up to 300 words)

> **Management Layer** - Agent Terraform >= 1.5.0 Python **Task Management**: Task get

### README headings

- A2A Gateway
- Why This Matters
- The Three-Layer Architecture
- What This Does
- Architecture
- Components
- A2A Operations Supported
- HTTP+JSON/REST Binding (RESTful URLs)
- JSON-RPC Binding (Single endpoint with method in body)
- Backend Support
- Quick Start
- Prerequisites
- 1. Configure Terraform Backend (for remote tfstate)
- 2. Set Variables
- 3. Build Lambda Package
- 4. Deploy
- 5. (Optional) Seed Example Permissions
- 6. (Optional) Private Deployment
- Option A: Let the gateway create a VPC
- Option B: Bring Your Own VPC (BYOVPC)
- Using the Gateway
- 1. Get Authentication Token
- Get gateway configuration
- Obtain JWT with required scopes
- 2. Register Backend Agents
- Standard A2A Server
- 3. Discover Agents
- 4. Semantic Search for Agents
- 5. Get Agent Card
- 6. Send Messages to Agents

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: The Three-Layer Architecture

> **Management Layer** - Agent

### Technology and requirements: Prerequisites

> Terraform >= 1.5.0 Python

### Limitations and security: Known Limitations

> **Task Management**: Task get

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 207,217 |
| HCL | 76,759 |
| Shell | 4,174 |
| Dockerfile | 1,053 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, moto, pytest, pytest-cov, python-dateutil, python-jose, requests
- examples/agent-async-code/Dockerfile (capture: captured)
- examples/agent-async-code/requirements.txt (capture: captured) — dependency clues: a2a-sdk, fastapi, protobuf, starlette, strands-agents, uvicorn
- examples/agent-calculator-code/Dockerfile (capture: captured)
- examples/agent-calculator-code/requirements.txt (capture: captured) — dependency clues: boto3, botocore, fastapi, strands-agents, uvicorn
- examples/agent-weather-code/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 23
- Forks at capture: 4
- Last updated: 2026-09-09T14:45:58Z
- Last pushed: 2026-07-02T19:27:54Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-a2a-gateway)
- [README](https://github.com/aws-samples/sample-a2a-gateway/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-a2a-gateway/issues)
- [Releases](https://github.com/aws-samples/sample-a2a-gateway/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
