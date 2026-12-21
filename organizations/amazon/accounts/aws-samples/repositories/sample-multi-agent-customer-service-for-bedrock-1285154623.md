# aws-samples/sample-multi-agent-customer-service-for-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-customer-service-for-bedrock](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock/blob/main/README.md)
- README blob SHA: d5b9ed2620ff9bc92bd2b5030564683643f04642
- README bytes captured: 51199
- README truncated at capture limit: False
- Repository ID: 1285154623
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T23:52:34+00:00

### Short excerpt (up to 300 words)

> python3 -m venv .venv *Editable source: docs/architecture.drawio — An **AWS account** and The agents apply the

### README headings

- Multi-Agent Customer Service Platform (Strands Agents + Amazon Bedrock)
- What it demonstrates
- Architecture — agents as tools
- Prerequisites
- Supported regions
- Quick start
- 1. Deploy the supporting infrastructure (Knowledge Base + Guardrail + CloudWatch)
- First time in this account/region only:
- 2. Sync the Knowledge Base
- poll until the job status is COMPLETE:
- 3. Run the agents (Streamlit demo)
- AWS_REGION, STRANDS_KNOWLEDGE_BASE_ID (=KnowledgeBaseId), GUARDRAIL_ID
- from the repo root:
- then, with AWS_REGION / STRANDS_KNOWLEDGE_BASE_ID / GUARDRAIL_ID set, from anywhere:
- 4. Run the unit tests (no AWS needed)
- from the repo root:
- 5. Run the adversarial account-access set (needs Bedrock, not the stack)
- Sample accounts (synthetic)
- Account access
- MCP server: share the read-only tools
- Run it locally in five minutes
- 1. Install (from the repo root)
- 2. List the tools and call one with MCP Inspector's command-line mode
- -> {"error": "ACCESS_DENIED", "reason": "ACCOUNT_MISMATCH", ...}
- 3. Connect Claude Code, then ask it "What's the balance on ACC-100123?"
- The signed-in account
- Why booking, cancelling and tickets stay in the agents
- MCP or in-code tools?
- Guardrails
- Guardrail design notes

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install (from the repo root)

> python3 -m venv .venv

### Architecture and design: Architecture — agents as tools

> *Editable source: docs/architecture.drawio —

### Technology and requirements: Prerequisites

> An **AWS account** and

### Limitations and security: Security

> The agents apply the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 270,733 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, mcp, pytest, strands-agents
- agents/requirements.txt (capture: captured) — dependency clues: boto3, strands-agents
- demo/requirements.txt (capture: captured) — dependency clues: boto3, strands-agents, streamlit
- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdklabs.generative-ai-cdk-constructs, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 3
- Last updated: 2026-11-24T06:54:35Z
- Last pushed: 2026-12-17T11:48:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock)
- [README](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock/issues)
- [Releases](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
