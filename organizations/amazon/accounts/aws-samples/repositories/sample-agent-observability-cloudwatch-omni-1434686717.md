# aws-samples/sample-agent-observability-cloudwatch-omni

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-observability-cloudwatch-omni](https://github.com/aws-samples/sample-agent-observability-cloudwatch-omni)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-observability-cloudwatch-omni/blob/main/README.md)
- README blob SHA: e62e762cdbef244a0e7ddea42437b694a401f96e
- README bytes captured: 8538
- README truncated at capture limit: False
- Repository ID: 1434686717
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:43:18+00:00

### Short excerpt (up to 300 words)

> scripts/dev-local-install.sh python >= 3.12 aws

### README headings

- Travel Concierge
- What's in here
- Required environment
- Prerequisites
- Deploy to prod (AgentCore)
- 1. SSM policies, DynamoDB tables, weather Lambda, 5 IAM roles.
- 2. Seed the DDB tables with mock flights/hotels inventory.
- 3. Build + push each agent's container, register as an AgentCore Runtime.
- 4. Launch the Streamlit UI.
- → http://localhost:8501
- For activities: see remote-agents/activities-cloudrun/README.md
- Run locally
- one-time dep install into the active venv
- start 6 agents; prints PIDs, pings every /ping
- Now invoke the orchestrator at http://127.0.0.1:8080 from the Omni Kiro
- extension's Test Agent / Playground view. Traces land in local mode
- Trace Explorer within seconds.
- Ctrl-C stops everything cleanly (SIGINT trap). Or:
- Run the prod UI
- → http://localhost:8501
- custom port: ./scripts/streamlit-prod.sh --port 8502
- Docs
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: one-time dep install into the active venv

> scripts/dev-local-install.sh

### Technology and requirements: Prerequisites

> python >= 3.12 aws

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 152,276 |
| Shell | 49,418 |
| Dockerfile | 2,123 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/requirements.txt (capture: captured) — dependency clues: boto3, requests, streamlit
- infra/setup.py (capture: captured)
- agents/budget/Dockerfile (capture: captured)
- agents/budget/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, boto3, crewai, fastapi, litellm, pydantic, uvicorn
- agents/flights/Dockerfile (capture: captured)
- agents/flights/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, fastapi, pydantic, strands-agents, uvicorn

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 1
- Last updated: 2026-11-11T07:18:49Z
- Last pushed: 2026-10-26T17:16:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-observability-cloudwatch-omni)
- [README](https://github.com/aws-samples/sample-agent-observability-cloudwatch-omni/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-observability-cloudwatch-omni/issues)
- [Releases](https://github.com/aws-samples/sample-agent-observability-cloudwatch-omni/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
