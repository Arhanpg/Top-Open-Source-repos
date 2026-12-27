# aws-samples/sample-agentic-network-operations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-network-operations](https://github.com/aws-samples/sample-agentic-network-operations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-network-operations/blob/main/README.md)
- README blob SHA: 382d9b118c294ee6a05b0b37c8770dc0946f1b8d
- README bytes captured: 32135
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
- Captured: 2026-12-27T12:19:49+00:00

### Short excerpt (up to 300 words)

> This project models a Everything is deployed with The numbers in the **Database**: Amazon Neptune Analytics See CONTRIBUTING for more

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
- Setup
- 1. Deploy the Data Infrastructure
- 2. Generate and Export Data (optional, skip for the demo)
- 3. Create the Neptune Analytics Graph
- Create the graph and import the data in one step. This takes 5-10 minutes.
- 4. Initialise the Workforce Database
- 5. Package the AgentCore Runtimes
- 6. Deploy the AgentCore Layer
- 7. Ask the Agent a Question
- 8. Query the Graph Directly (optional)
- MCP Tools
- 1. PSR Lookup Tool (`lambda_psr_lookup_tool`)
- Handling Real PSR Data
- 2. Postcode to Lat/Long Tool (`lambda-postcode-to-geo-info`)
- 3. Weather Forecast Tool (`lambda-get-forecast-for-latlong`)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project models a

### Getting started and usage: Quick Start

> Everything is deployed with

### Architecture and design: Architecture

> The numbers in the

### Technology and requirements: Technology Stack

> **Database**: Amazon Neptune Analytics

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 366,549 |
| HTML | 15,087 |
| Shell | 4,584 |
| PLpgSQL | 1,639 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3
- agentcore/neptune_mcp_runtime/requirements.txt (capture: captured) — dependency clues: awslabs.amazon-neptune-mcp-server
- agentcore/network_operations_agent/pyproject.toml (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, httpx, mcp, python-dateutil, python-dotenv, requests, strands-agents, strands-agents-tools
- src/lambda-get-forecast-for-latlong/requirements.txt (capture: captured) — dependency clues: requests
- src/lambda-postcode-to-geo-info/requirements.txt (capture: captured) — dependency clues: requests
- src/lambda_neptune_stop/requirements.txt (capture: captured) — dependency clues: boto3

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
- Last pushed: 2026-12-23T07:41:23Z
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
