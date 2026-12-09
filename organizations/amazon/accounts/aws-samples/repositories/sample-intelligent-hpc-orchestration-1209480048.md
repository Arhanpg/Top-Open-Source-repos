# aws-samples/sample-intelligent-hpc-orchestration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-intelligent-hpc-orchestration](https://github.com/aws-samples/sample-intelligent-hpc-orchestration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-intelligent-hpc-orchestration/blob/main/README.md)
- README blob SHA: 263f0285cc9648db4ea298bc11cc04aae073275b
- README bytes captured: 15375
- README truncated at capture limit: False
- Repository ID: 1209480048
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:00:05+00:00

### Short excerpt (up to 300 words)

> cd debugger-agent # or ┌─────────────────────────────────────────┐ │ Your Orchestration **Framework**: LangGraph 0.2.45 **LLM**: See CONTRIBUTING for more

### README headings

- HPC Orchestration AI Agents
- Agents
- 1. Debugger Agent (`debugger-agent/`)
- 2. Ops Helper Agent (`ops-helper-agent/`)
- Technology Stack
- Local Development
- Setup
- Install dependencies for either agent
- Testing
- Run agent locally
- Expected output: JSON response with diagnosis/recommendation
- Environment Variables
- Deployment
- Prerequisites
- Step 1: Clone the Repository
- Step 2: Create Amazon Elastic Container Repositories
- Step 3: Build and Push Container Images
- Recommendation Agent
- Diagnosis Agent
- Step 4: Create an IAM Execution Role
- Step 5: Add Required Permissions to the Role
- Step 6: Deploy Agent Runtimes
- Step 7: Test the Recommendation Agent
- Step 8: Create and Test the Diagnosis Agent
- Step 9: Wire the Agents into Your Job Orchestration Logic
- Architecture
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies for either agent

> cd debugger-agent # or

### Architecture and design: Architecture

> ┌─────────────────────────────────────────┐ │ Your Orchestration

### Technology and requirements: Technology Stack

> **Framework**: LangGraph 0.2.45 **LLM**:

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 126,018 |
| Dockerfile | 1,625 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- debugger-agent/Dockerfile (capture: captured)
- debugger-agent/requirements.txt (capture: captured) — dependency clues: boto3, langchain-aws, langchain-core, langgraph, pydantic
- ops-helper-agent/Dockerfile (capture: captured)
- ops-helper-agent/requirements.txt (capture: captured) — dependency clues: boto3, langchain-aws, langchain-core, langgraph, pydantic

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-30T16:08:23Z
- Last pushed: 2026-06-30T16:08:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-intelligent-hpc-orchestration)
- [README](https://github.com/aws-samples/sample-intelligent-hpc-orchestration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-intelligent-hpc-orchestration/issues)
- [Releases](https://github.com/aws-samples/sample-intelligent-hpc-orchestration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
