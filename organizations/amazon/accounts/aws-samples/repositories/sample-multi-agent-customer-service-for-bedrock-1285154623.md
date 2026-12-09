# aws-samples/sample-multi-agent-customer-service-for-bedrock

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-agent-customer-service-for-bedrock](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-agent-customer-service-for-bedrock/blob/main/README.md)
- README blob SHA: 249a728cf9251def9b7399ffa7a5fcaa5dd3da7c
- README bytes captured: 32048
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
- Captured: 2026-12-09T19:00:03+00:00

### Short excerpt (up to 300 words)

> *Editable source: docs/architecture.drawio — An **AWS account** and The agents apply the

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
- Sample accounts (synthetic)
- Guardrails
- Guardrail design notes
- Guardrail PII tradeoff
- What the guardrail doesn't cover
- Observability
- Customise for your industry
- Example: rebrand the infra resources
- ...and rebrand the running agents (no code change):
- Model configuration
- Knowledge base: use your own data
- Production deployment
- agentcore_app.py
- Configure the runtime from your entrypoint (auto-creates the execution role
- and ECR repo; pass -er <role-arn> to use an existing role):
- Build the container, push to ECR, and deploy to AgentCore Runtime:

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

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
| Python | 127,922 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, strands-agents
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
- Last pushed: 2026-11-04T14:21:43Z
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
