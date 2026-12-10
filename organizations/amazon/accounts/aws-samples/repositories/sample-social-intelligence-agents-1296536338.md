# aws-samples/sample-social-intelligence-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-social-intelligence-agents](https://github.com/aws-samples/sample-social-intelligence-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-social-intelligence-agents/blob/main/README.md)
- README blob SHA: e8b001403e8883f20b23a98bccf3e74d985a881c
- README bytes captured: 28926
- README truncated at capture limit: False
- Repository ID: 1296536338
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:49:36+00:00

### Short excerpt (up to 300 words)

> The Streamlit demo and **4 specialized agents**: Graph git clone https://github.com/aws-samples/sample-social-intelligence-agents.git cd The Streamlit demo and Python 3.14 Node.js 22 IAM authentication on all

### README headings

- Building Multi-Agent Social Intelligence with Strands Agents and Amazon Bedrock AgentCore
- Architecture Overview
- Key Features
- Project Structure
- Adding a New Tool
- Prerequisites
- Getting Started
- 1. Install dependencies
- 2. Deploy infrastructure
- Set the deploy Region. AWS_REGION takes precedence over CDK_DEFAULT_REGION in the
- credential chain, so export AWS_REGION to be sure the stack lands where you intend.
- 3. Populate API credentials (optional)
- YouTube Data API key (raises YouTube tool reliability)
- Optional: GitHub token (raises GitHub rate limit 60 -> 5000 req/hr)
- Optional: Reddit OAuth2 client credentials (JSON)
- Optional: Product Hunt API token
- 4. Invoke
- 5. Run evaluation
- No AWS credentials required
- Deployed runtime smoke test; use EVAL_PATTERN=both to exercise both orchestrators
- 6. Configure observability and benchmark
- Tokens are read from Strands spans after one 300-second ingestion wait.
- Supply current model-specific pricing only when a cost calculation is required.
- 7. Run the Streamlit demo (optional)
- Edit .env: set AGENTCORE_AGENT_ARN and AWS_DEFAULT_REGION from CDK outputs
- 8. Existing DynamoDB table migration
- Wait until product-name-index is ACTIVE before continuing.
- Wait until dedup-partition-discovered-at-index is ACTIVE before continuing.
- Orchestration Patterns: Graph vs Swarm
- Agents, tools, and outputs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> The Streamlit demo and

### Features and capabilities: Key Features

> **4 specialized agents**: Graph

### Getting started and usage: 1. Install dependencies

> git clone https://github.com/aws-samples/sample-social-intelligence-agents.git cd

### Architecture and design: Architecture Overview

> The Streamlit demo and

### Technology and requirements: Prerequisites

> Python 3.14 Node.js 22

### Limitations and security: Security

> IAM authentication on all

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 548,643 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, bedrock-agentcore, boto3, cdk-nag, constructs, httpx, jinja2, markupsafe, mcp-proxy-for-aws, pillow, pip, pydantic, pytest, pytest-cov, python-dotenv, pyyaml, ruff, strands-agents, streamlit
- infra/requirements.txt (capture: captured)
- infra/lambda/requirements.txt (capture: captured) — dependency clues: httpx

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 2
- Last updated: 2026-10-07T11:13:06Z
- Last pushed: 2026-11-20T01:27:39Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-social-intelligence-agents)
- [README](https://github.com/aws-samples/sample-social-intelligence-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-social-intelligence-agents/issues)
- [Releases](https://github.com/aws-samples/sample-social-intelligence-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
