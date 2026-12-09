# aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore/blob/main/README.md)
- README blob SHA: 56695ba917d2b6e456542bb64ac50712bae8b714
- README bytes captured: 26762
- README truncated at capture limit: False
- Repository ID: 1312842156
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample data-residency-compliant chatbot with Amazon Bedrock AgentCore: in-region (ap-south-1) inference with governed read-only SQL tools against Aurora PostgreSQL

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:56:48+00:00

### Short excerpt (up to 300 words)

> *Figure 1: Target architecture. An AWS account with The chatbot answers natural-language

### README headings

- Data-residency chatbot with Amazon Bedrock AgentCore
- Architecture
- Five data-residency controls
- Deploying the solution
- Prerequisites
- Step 0 — choose your model
- Option A — CloudFormation launcher (recommended)
- Option B — run deploy.py yourself (laptop/EC2 with Docker or finch)
- Changing the model later
- Governed text-to-SQL security design
- What kinds of questions it handles
- Comparing this approach to Amazon Bedrock Knowledge Bases
- Production considerations (deploying against an existing database)
- Before you use this in production
- Clean up
- Adapting to your Region and use case
- Documentation
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> *Figure 1: Target architecture.

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Governed text-to-SQL security design

> The chatbot answers natural-language

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 342,416 |
| HTML | 17,700 |
| Shell | 6,679 |
| Dockerfile | 1,555 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, httpx, hypothesis, mcp, psycopg, pytest, pyyaml, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 2
- Last updated: 2026-09-21T07:22:16Z
- Last pushed: 2026-11-27T11:40:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-data-residency-chatbot-with-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
