# aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore](https://github.com/aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 8c9b05d6e9bd8ef89d099849317fbd63afad9150
- README bytes captured: 11467
- README truncated at capture limit: False
- Repository ID: 1152451829
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:14:03+00:00

### Short excerpt (up to 300 words)

> This repo demonstrates four different patterns for handling long-running tasks in Model Context Protocol (MCP) servers, along with strands agent/agentcore implementations and testing frameworks.

### README headings

- Build long-running MCP servers on Amazon Bedrock AgentCore with Strands Agent integration
- Repo Structure
- Context Messaging Approach
- Pattern 1: Periodic Progress Messaging  (`mcp_server_pattern1.py`)
- Pattern 2: Context Messaging (Background Timer) (`mcp_server_pattern2.py`)
- Async Task Management
- Pattern 3: In-memory (`mcp_server_pattern3.py`)
- Pattern 4: Extermal Memory (Agentcore + Strands Agent Implemenmtation)   (`mcp_server_pattern4.py`)
- Configure AgentCore memory
- Create session manager for automatic memory handling
- Create agent with session manager
- Testing and Deployment
- Local MCP Test (`local_mcp_test.sh`)
- Select pattern (1-4)
- Test Strands agent + MCP server integration
- Local AgentCore Simulation (`local_agentcore_mcp_test.sh`)
- Select pattern (1-4)
- Test AgentCore runtime simulation
- Production Deployment (`deploy.py`)
- Configuration
- Memory Configuration (`config.json`)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Build long-running MCP servers on Amazon Bedrock AgentCore with Strands Agent integration

> This repo demonstrates four different patterns for handling long-running tasks in Model Context Protocol (MCP) servers, along with strands agent/agentcore implementations and testing frameworks.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 105,342 |
| Shell | 5,675 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, json_repair, mcp, strands-agents, strands-agents-tools
- agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, json_repair, mcp, strands-agents, strands-agents-tools
- mcp/requirements.txt (capture: captured) — dependency clues: bedrock_agentcore, boto3, mcp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-09-05T03:14:17Z
- Last pushed: 2026-02-07T23:05:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-mcp-for-long-runing-tasks-with-amazon-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
