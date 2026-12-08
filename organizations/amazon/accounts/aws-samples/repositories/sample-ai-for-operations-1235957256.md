# aws-samples/sample-ai-for-operations

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-for-operations](https://github.com/aws-samples/sample-ai-for-operations)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-for-operations/blob/main/README.md)
- README blob SHA: 82436305bcb6a5e8a5f5a5f29586c29dc95b814e
- README bytes captured: 23171
- README truncated at capture limit: False
- Repository ID: 1235957256
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T03:45:52+00:00

### Short excerpt (up to 300 words)

> Each agent has its These agents are built Every agent is written (cd security/access-key-compromise-responder && ./deploy.sh)

### README headings

- Sample AI Agents for Operations
- Agents by Domain
- Choosing a Health agent
- Repository Structure
- Design Principles
- Agent Autonomy Levels
- Technology Stack
- Getting Started
- Health — AWS Health Event Triage Agent (see its QUICKSTART.md for CDK bootstrap and org-wide setup)
- Health — AWS Health Notification Agent
- Observability — MIO Agent
- Cloud Governance — Bedrock Quota Assistant
- Cloud Governance — DART Agent
- Resiliency — Network Routing Drift Checker (copy deploy.env.example to .deploy.env and set SCHEDULE_TIMEZONE first)
- Security — AKC Responder (upload its skill to your AWS DevOps Agent Space first; see its README)
- Security — Bedrock Permissions Audit (read-only CLI; audits the account your credentials belong to)
- Security — Network Flow Insight (synthetic demo, no AWS access needed; see its README to deploy)
- Clone a single agent
- Customise with Kiro IDE
- How to customise an agent
- Example customisations
- Contributing
- Agent Design Standards
- Security
- Important Notes
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> Each agent has its

### Architecture and design: Design Principles

> These agents are built

### Technology and requirements: Technology Stack

> Every agent is written

### Limitations and security: Security — AKC Responder (upload its skill to your AWS DevOps Agent Space first; see its README)

> (cd security/access-key-compromise-responder && ./deploy.sh)

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,983,781 |
| TypeScript | 342,902 |
| Shell | 34,386 |
| Makefile | 12,020 |
| Dockerfile | 8,078 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- governance/bedrock-quota-assistant/Makefile (capture: captured)
- governance/dart-agent/Dockerfile (capture: captured)
- governance/dart-agent/Makefile (capture: captured)
- governance/dart-agent/requirements.txt (capture: captured) — dependency clues: boto3, botocore, chardet, datasketch, polars, pyarrow, python-dateutil, strands-agents, strands-agents-tools, tiktoken, urllib3
- health/aws-health-event-triage-agent/Makefile (capture: captured)
- health/aws-health-event-triage-agent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, hypothesis, pytest, python-dateutil, requests, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 9
- Last updated: 2026-11-11T13:52:49Z
- Last pushed: 2026-11-30T10:59:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-for-operations)
- [README](https://github.com/aws-samples/sample-ai-for-operations/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-for-operations/issues)
- [Releases](https://github.com/aws-samples/sample-ai-for-operations/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
