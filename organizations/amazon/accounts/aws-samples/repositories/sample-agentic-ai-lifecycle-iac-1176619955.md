# aws-samples/sample-agentic-ai-lifecycle-iac

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-ai-lifecycle-iac](https://github.com/aws-samples/sample-agentic-ai-lifecycle-iac)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-ai-lifecycle-iac/blob/main/README.md)
- README blob SHA: 1e432dd3aa4da0eb20d979068a35bcf5f09de94f
- README bytes captured: 12356
- README truncated at capture limit: False
- Repository ID: 1176619955
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:43:10+00:00

### Short excerpt (up to 300 words)

> AWS account with Bedrock Bedrock Guardrails (content filtering,

### README headings

- AgentCore DevOps Solution
- Architecture
- Repository Structure
- Components
- Agent Application
- Infrastructure Modules
- Security
- Observability
- IAM Permissions
- Agent Execution Role
- Gateway Execution Role
- Quick Start
- Prerequisites
- 1. Foundation Setup
- Run the foundation setup script
- 2. Deploy Infrastructure
- Update terraform.tfvars with your ECR container URI
- Change this to the right URL - using dev-latest tag for dev environment
- Update backend.tf with your bucket name
- 3. Build and Push Agent Container
- Tag and push to ECR (automated via GitHub Actions workflow 01)
- 4. Test the AgentCore Runtime
- CI/CD Pipeline
- Testing
- AgentCore Runtime Validation
- 1. Model Validation
- 2. Guardrail Validation
- 3. Code Interpreter Validation
- 4. Browser Validation
- 5. Gateway Validation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> AWS account with Bedrock

### Limitations and security: Security

> Bedrock Guardrails (content filtering,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 127,289 |
| Shell | 38,091 |
| Python | 29,213 |
| Dockerfile | 927 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-app/Dockerfile (capture: captured)
- agent-app/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, cryptography, httpx, pillow, playwright, requests, rich, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 0
- Last updated: 2026-11-27T07:15:21Z
- Last pushed: 2026-08-03T09:37:16Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-ai-lifecycle-iac)
- [README](https://github.com/aws-samples/sample-agentic-ai-lifecycle-iac/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-ai-lifecycle-iac/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-ai-lifecycle-iac/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
