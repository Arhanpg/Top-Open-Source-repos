# aws-samples/sample-production-agent-operations-agentcore-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-production-agent-operations-agentcore-workshop](https://github.com/aws-samples/sample-production-agent-operations-agentcore-workshop)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-production-agent-operations-agentcore-workshop/blob/main/README.md)
- README blob SHA: 55a6c2923039243c5b6c2969dc2d7be1d3304f6f
- README bytes captured: 9194
- README truncated at capture limit: False
- Repository ID: 1258848659
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:33:50+00:00

### Short excerpt (up to 300 words)

> Writing the agent loop Completion of the Strands If you discover a

### README headings

- Production Agent Operations with AgentCore
- What is an agent harness?
- Workshop: Production Agent Operations (90 min)
- What you'll learn
- Environment setup
- Clone the repo
- Create a virtual environment
- Install dependencies (or use each module's requirements.txt)
- bedrock-agentcore-starter-toolkit provides the `agentcore` CLI used in Modules 4-6
- Configure AWS credentials (Strands and AgentCore use Bedrock by default)
- Prerequisites
- How the modules fit together
- Troubleshooting
- Resources
- Cleanup
- Module 5: delete the managed harness (use the harnessId from create_harness / list_harnesses)
- ctrl.delete_harness(harnessId=HARNESS_ID)
- Module 1: delete the Gateway targets first, then the Gateway
- Module 3: delete the Memory resource
- Module 1: delete the three customer-service Lambda functions and their execution role
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is an agent harness?

> Writing the agent loop

### Technology and requirements: Prerequisites

> Completion of the Strands

### Limitations and security: Security

> If you discover a

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 93,533 |
| Python | 10,910 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- 01-gateway-lambda-tools/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- 02-mcp-iam-client/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- 03-agentcore-memory/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, strands-agents
- 04-observability/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, strands-agents
- 05-managed-harness/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3
- 06-export-to-strands/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-06-11T19:08:50Z
- Last pushed: 2026-06-10T23:29:35Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-production-agent-operations-agentcore-workshop)
- [README](https://github.com/aws-samples/sample-production-agent-operations-agentcore-workshop/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-production-agent-operations-agentcore-workshop/issues)
- [Releases](https://github.com/aws-samples/sample-production-agent-operations-agentcore-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
