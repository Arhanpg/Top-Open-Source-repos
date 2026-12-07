# aws-samples/sample-agent-omnimesh

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-omnimesh](https://github.com/aws-samples/sample-agent-omnimesh)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-omnimesh/blob/main/README.md)
- README blob SHA: 2ee3c761174861575d6e8d6efe5530335c31ec06
- README bytes captured: 19394
- README truncated at capture limit: False
- Repository ID: 1069292384
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Omnimesh - Universal network of agents and services

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:43:58+00:00

### Short excerpt (up to 300 words)

> **WATCH THE E2E DEMONSTRATION **Dual Authentication**: Handles both uv sync 1. **Global Memory** - uv sync

### README headings

- Agent Omnimesh - Enterprise IT Assistant: Multi-Agentic Implementation with AgentCore, LangGraph & Strands
- Overview
- Proposed Flows
- Scenario 1: Deterministic Routing to Sub-Agents - User Request Contains Service Context
- Scenario 2: User Request Metadata Contains No Service Context
- Solution Implementation
- Agent Infrastructure: AgentCore & Agent Registry
- AgentCore Runtime
- AgentCore Gateway
- Key features:
- Agent Registry
- AgentCore Memory
- Memory Functionality
- Memory Architecture - Two-Layer Structure
- AgentCore Identity
- IT Support Assistant: Strands Graph
- Strands Architectural Flow
- Nodes & Edges
- Running the Solution in Your AWS Account
- Step 1: Create Sub-Agents
- Step 2: Configure Agent Identity (IDP)
- Step 3: Create AgentCore Gateway
- Step 4: Create Knowledge Base and Guardrails (Optional)
- Step 5: Create Agent Registry
- Step 6: Configure the Orchestrator Agent
- Required Configurations:
- Key Files:
- Streamlit Application:
- Step 7: Run the Orchestrator
- Navigate to the orchestrator directory

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> **WATCH THE E2E DEMONSTRATION

### Features and capabilities: Key features:

> **Dual Authentication**: Handles both

### Getting started and usage: Install dependencies (if using uv)

> uv sync

### Architecture and design: Memory Architecture - Two-Layer Structure

> 1. **Global Memory** -

### Technology and requirements: Install dependencies (if using uv)

> uv sync

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 498,702 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, constructs, fuzzywuzzy, jsonschema, langchain, langchain-aws, langchain-community, langchain-core, langgraph, opensearch-py, opentelemetry-api, opentelemetry-instrumentation, python-dotenv, pyyaml, retrying, scikit-learn
- agents/orchestrator/requirements.txt (capture: captured) — dependency clues: boto3, langchain-community, numpy, pandas, python-dotenv, requests, scikit-learn, streamlit
- agents/sub_agents/database_agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, langchain-aws, langchain-community, langchain-core, langgraph
- agents/sub_agents/development_tools_agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, langchain-aws, langchain-community, langchain-core, langgraph
- agents/sub_agents/infrastructure_agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, langchain-aws, langchain-community, langchain-core, langgraph
- agents/sub_agents/service_desk_agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, langchain-aws, langchain-community, langchain-core, langgraph

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 3
- Last updated: 2026-10-30T00:39:03Z
- Last pushed: 2026-10-01T20:33:14Z
- Topics: agentic-ai, agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-omnimesh)
- [README](https://github.com/aws-samples/sample-agent-omnimesh/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-omnimesh/issues)
- [Releases](https://github.com/aws-samples/sample-agent-omnimesh/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
