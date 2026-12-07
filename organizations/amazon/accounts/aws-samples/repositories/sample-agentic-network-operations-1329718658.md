# aws-samples/sample-agentic-network-operations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-network-operations](https://github.com/aws-samples/sample-agentic-network-operations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-network-operations/blob/main/README.md)
- README blob SHA: 84d1100325ab26619ce40217a73ed062b190d42b
- README bytes captured: 22299
- README truncated at capture limit: False
- Repository ID: 1329718658
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This sample shows how Amazon Bedrock AgentCore and Neptune Analytics can reduce system-hopping in energy and critical-infrastructure operations. An AI agent combines synthetic network topology, weather, vulnerability, and workforce data to support outage planning and incident responses.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:22:47+00:00

### Short excerpt (up to 300 words)

> This project models a "Show me all houses (cd agentcore/network_operations_agent && uv **Database**: Amazon Neptune Analytics See CONTRIBUTING for more

### README headings

- Agentic Operations for the Unicorn Power Electricity Distribution Network
- Demo questions
- Quick Links
- Overview
- Architecture
- Technology Stack
- Useful Links
- Model Choice
- Why Neptune Analytics?
- Vector Search Decision
- Bedrock Knowledgebase GraphRAG vs Direct use of Neptune Analytics
- Neptune MCP Server Integration via AgentCore Runtime
- Network Scale
- Property Distribution
- Quick Start
- 1. Deploy Infrastructure
- Deploy S3 bucket and IAM role
- Note the outputs - you'll need the bucket name and role ARN
- 2. Generate and Export Data
- Activate Python environment
- Generate mock network data
- Export to Neptune Analytics CSV format
- 3. Upload to S3
- Use the command from SAM outputs, or:
- 4. Create Neptune Analytics Graph
- Create graph
- Import data (use role ARN from SAM outputs)
- 5. Query the Network
- Set this to the graph identifier returned by create-graph-using-import-task.
- Run a named, parameterized openCypher example.

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project models a

### Getting started and usage: Natural Language Query Examples

> "Show me all houses

### Architecture and design: Run the AgentCore Gateway architecture regression test

> (cd agentcore/network_operations_agent && uv

### Technology and requirements: Technology Stack

> **Database**: Amazon Neptune Analytics

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 431,941 |
| HTML | 15,087 |
| Shell | 4,584 |
| PLpgSQL | 1,639 |
| Dockerfile | 1,532 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3
- agentcore/neptune_mcp_runtime/Dockerfile (capture: captured)
- agentcore/neptune_mcp_runtime/requirements.txt (capture: captured) — dependency clues: awslabs.amazon-neptune-mcp-server
- agentcore/network_operations_agent/Dockerfile (capture: captured)
- agentcore/network_operations_agent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, httpx, mcp, pytest, pytest-asyncio, python-dateutil, python-dotenv, requests, strands-agents, strands-agents-tools
- src/lambda-get-forecast-for-latlong/requirements.txt (capture: captured) — dependency clues: requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-08-18T07:08:45Z
- Last pushed: 2026-10-31T11:25:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-network-operations)
- [README](https://github.com/aws-samples/sample-agentic-network-operations/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-network-operations/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-network-operations/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
