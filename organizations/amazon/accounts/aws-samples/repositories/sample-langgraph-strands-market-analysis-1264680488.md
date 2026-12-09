# aws-samples/sample-langgraph-strands-market-analysis

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-langgraph-strands-market-analysis](https://github.com/aws-samples/sample-langgraph-strands-market-analysis)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-langgraph-strands-market-analysis/blob/main/README.md)
- README blob SHA: 98bf1251d9bcf19ca573b5555f6c4aac397c19ff
- README bytes captured: 6910
- README truncated at capture limit: False
- Repository ID: 1264680488
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:43:15+00:00

### Short excerpt (up to 300 words)

> The sample demonstrates a git clone https://github.com/aws-samples/sample-market-surveillance-langgraph-strands-agentcore.git cd ┌──────────────────────────────────────────────────────────┐ │ Streamlit UI Python 3.11+ AWS CLI What trades happened on

### README headings

- Market Surveillance Agent with LangGraph and Strands on AgentCore
- Overview
- Architecture
- Specialist agents
- Prerequisites
- Deployment
- 1. Clone and install
- 2. Configure
- 3. Deploy to AgentCore
- Full deployment: IAM role, ECR repo, Docker build, AgentCore runtime
- First deployment takes ~5 minutes while AgentCore provisions the runtime
- 4. Run the Streamlit UI
- Opens at http://localhost:8501
- Alternative: Step-by-Step Workshop Notebook
- Usage
- Sample queries
- Single-agent (security monitor)
- Multi-agent (security + risk)
- Multi-day (broker monitor)
- External intelligence (intel analyst)
- Local testing
- Option A: Streamlit against deployed AgentCore (requires make deploy)
- Option B: Workflow directly (no AgentCore, fast iteration)
- Option C: api.py locally (mimics the AgentCore container)
- Mock data
- Cleanup
- Makefile reference
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The sample demonstrates a

### Getting started and usage: 1. Clone and install

> git clone https://github.com/aws-samples/sample-market-surveillance-langgraph-strands-agentcore.git cd

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────┐ │ Streamlit UI

### Technology and requirements: Prerequisites

> Python 3.11+ AWS CLI

### Limitations and security: Single-agent (security monitor)

> What trades happened on

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 126,285 |
| Jupyter Notebook | 70,132 |
| Shell | 15,492 |
| Makefile | 2,094 |
| Dockerfile | 1,020 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, fastapi, langchain, langchain-aws, langchain-community, langchain-core, langgraph, langgraph-checkpoint-aws, numpy, pandas, pandasql, python-dotenv, requests, sseclient, strands-agents, strands-agents-tools, streamlit

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-08-15T13:43:54Z
- Last pushed: 2026-11-04T02:58:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-langgraph-strands-market-analysis)
- [README](https://github.com/aws-samples/sample-langgraph-strands-market-analysis/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-langgraph-strands-market-analysis/issues)
- [Releases](https://github.com/aws-samples/sample-langgraph-strands-market-analysis/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
