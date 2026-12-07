# aws-samples/sample-agentic-ai-lifecycle-aws-native

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-ai-lifecycle-aws-native](https://github.com/aws-samples/sample-agentic-ai-lifecycle-aws-native)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-ai-lifecycle-aws-native/blob/main/README.md)
- README blob SHA: 392e411afcb04b423256770b5303e5426003688e
- README bytes captured: 13940
- README truncated at capture limit: False
- Repository ID: 1237576161
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:42:22+00:00

### Short excerpt (up to 300 words)

> AWS account with **Amazon Amazon Bedrock Guardrails (content

### README headings

- AgentCore DevOps Solution (CloudFormation + CodePipeline)
- Architecture
- Repository Structure
- Terraform → CloudFormation Mapping
- Components
- Agent Application
- Infrastructure (Nested Stacks)
- Lambda Function (Gateway Target)
- Security
- Quick Start
- Prerequisites
- 1. Clone the Repository
- 2. Foundation Setup
- 3. Push Code to CodeCommit
- Add CodeCommit remote (URL printed by setup-foundation.sh)
- 4. Wait for Pipeline (~10 minutes)
- 5. Test in Agent Sandbox
- 6. Cleanup (when done)
- Step 1: Destroy the application stack
- Wait for the build to complete (~3 min), then:
- Step 2: Destroy the foundation (CI/CD pipeline, S3 buckets, ECR)
- Manual Deployment (Alternative — without pipeline)
- Upload templates
- Deploy stack
- CI/CD Architecture
- Automated Pipeline (runs on every push)
- Standalone Operations (manual trigger only)
- Update Runtime (rollback/rollforward to specific version)
- Destroy Infrastructure
- Environment Variables (Agent Runtime)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> AWS account with **Amazon

### Limitations and security: Security

> Amazon Bedrock Guardrails (content

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,994 |
| Shell | 10,219 |
| Dockerfile | 950 |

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
- Stars at capture: 8
- Forks at capture: 0
- Last updated: 2026-11-27T07:15:15Z
- Last pushed: 2026-11-23T05:32:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-ai-lifecycle-aws-native)
- [README](https://github.com/aws-samples/sample-agentic-ai-lifecycle-aws-native/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-ai-lifecycle-aws-native/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-ai-lifecycle-aws-native/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
