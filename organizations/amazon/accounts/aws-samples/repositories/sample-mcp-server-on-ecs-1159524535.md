# aws-samples/sample-mcp-server-on-ecs

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-server-on-ecs](https://github.com/aws-samples/sample-mcp-server-on-ecs)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-server-on-ecs/blob/main/README.md)
- README blob SHA: 763f92871d5b2e98c2be3a2d2201b3ac2b4c0e71
- README bytes captured: 19972
- README truncated at capture limit: False
- Repository ID: 1159524535
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:18:04+00:00

### Short excerpt (up to 300 words)

> **AWS CLI v2 ≥ See CONTRIBUTING for more

### README headings

- MCP on Amazon ECS with Service Connect
- Solution Architecture Overview
- Workflow
- Key Components
- Prerequisites
- Directory Structure
- Deployment
- Step 1: Clone Repository and Set Variables
- Set your variables (modify these for your environment)
- Step 2: Deploy Infrastructure
- Should output CREATE_COMPLETE
- Step 3: Get Stack Outputs
- Step 4: Login to Amazon ECR
- Step 5: Upload Product Catalog
- Should return product-catalog.json with size ~5 KiB
- Step 6: Build and Push Docker Images
- MCP Server
- Agent
- UI
- Each should return an imageDigest — if empty, the push failed
- Step 7: Create Service Connect Config Files
- Step 8: Deploy Amazon ECS Services
- MCP Server Service
- Agent Service
- UI Service (Express Mode)
- Step 9: Verify Deployment
- Check service status
- Get UI public URL via Express Mode API
- Step 10: Test the Application
- Agent logs — look for Amazon Bedrock or MCP connection errors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> **AWS CLI v2 ≥

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 25,570 |
| Shell | 15,250 |
| Dockerfile | 9,254 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent/Dockerfile (capture: captured)
- agent/requirements.txt (capture: captured) — dependency clues: boto3, flask, mcp, python-dotenv, requests, strands-agents
- mcp-server/Dockerfile (capture: captured)
- mcp-server/requirements.txt (capture: captured) — dependency clues: boto3, fastmcp, python-dotenv
- ui/Dockerfile (capture: captured)
- ui/requirements.txt (capture: captured) — dependency clues: fastapi, gradio, requests, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-07-08T22:04:52Z
- Last pushed: 2026-04-21T23:24:34Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-server-on-ecs)
- [README](https://github.com/aws-samples/sample-mcp-server-on-ecs/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-server-on-ecs/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-server-on-ecs/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
