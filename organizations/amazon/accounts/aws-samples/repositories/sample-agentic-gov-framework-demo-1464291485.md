# aws-samples/sample-agentic-gov-framework-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-gov-framework-demo](https://github.com/aws-samples/sample-agentic-gov-framework-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-gov-framework-demo/blob/main/README.md)
- README blob SHA: c6e8d06819317d024f2ad1117189fc2405476808
- README bytes captured: 36468
- README truncated at capture limit: False
- Repository ID: 1464291485
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T15:16:10+00:00

### Short excerpt (up to 300 words)

> The demos run in ┌─────────────────────────────────────────────────────────────────────┐ │ GOVERNANCE ENVELOPE Python 3.11 or later What a presenter sees

### README headings

- FSI Agentic Compliance — GPU-Accelerated Fraud Detection with Governance Envelope
- Disclaimers
- Architecture
- Three Non-Human Identities (NHI)
- Prerequisites
- Quick Start
- Create virtual environment and install dependencies
- Run all demos locally (uses cached output, works anywhere)
- Create your console sign-in once (prompts for a password, 12+ characters)
- Launch the Streamlit dashboard (127.0.0.1 only; sign in as the operator above)
- Run compliance gate (219 assertions; needs Node.js)
- Run test suite (3,000+ tests)
- Demo Scripts
- Local Mode (default — cached demos)
- Live Mode (requires deployed AWS infrastructure + Bedrock access)
- Streamlit Dashboard
- AWS Deployment
- Prerequisites
- Validate without deploying
- Deploy all stacks + agents: package -> gate-sign -> verify-gate-artifact -> deploy
- (first time: bootstrap and KMS-sign the registry, see below)
- Run demos against live AWS
- Launch dashboard pointing at live data
- Tear down all AWS resources when done (aborts while a governance hold is active)
- Deploy chain
- What Gets Deployed
- Write-once audit archive
- Running in Live Mode
- Set required environment variables
- Run detection with CPU mode (no GPU required)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start

> The demos run in

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ GOVERNANCE ENVELOPE

### Technology and requirements: Prerequisites

> Python 3.11 or later

### Limitations and security: Demo behavior changes (security remediation)

> What a presenter sees

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,624,276 |
| Makefile | 18,047 |
| Standard ML | 410 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, botocore, jmespath, networkx, numpy, pandas, pytest, python-dateutil, s3transfer, urllib3
- requirements.txt (capture: captured) — dependency clues: boto3, botocore, jmespath, networkx, numpy, pandas, plotly, python-dateutil, s3transfer, streamlit, urllib3
- agentcore/compliance_agent/requirements.txt (capture: captured) — dependency clues: boto3
- agentcore/detection_agent/requirements.txt (capture: captured) — dependency clues: boto3, networkx, numpy, pandas
- agentcore/executor_agent/requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-12-04T22:25:43Z
- Last pushed: 2026-11-23T16:47:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-gov-framework-demo)
- [README](https://github.com/aws-samples/sample-agentic-gov-framework-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-gov-framework-demo/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-gov-framework-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
