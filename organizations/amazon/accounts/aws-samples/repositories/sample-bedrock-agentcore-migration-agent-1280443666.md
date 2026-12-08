# aws-samples/sample-bedrock-agentcore-migration-agent

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-bedrock-agentcore-migration-agent](https://github.com/aws-samples/sample-bedrock-agentcore-migration-agent)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-bedrock-agentcore-migration-agent/blob/main/README.md)
- README blob SHA: 6935a0339b6194bfb82ff768d8ecf7dff8f01817
- README bytes captured: 8935
- README truncated at capture limit: False
- Repository ID: 1280443666
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:33:12+00:00

### Short excerpt (up to 300 words)

> User → ALB (OIDC AWS account with admin See CONTRIBUTING for how

### README headings

- MigX Agents — AI-Powered Migration Expert Platform
- Architecture
- Prerequisites
- Quick Start
- 0. Set your AWS profile (used by all scripts)
- 1. Configure — edit infrastructure/cdk.json
- Set: account, region, admin_aliases
- 2. Deploy infrastructure (VPC, ALB, Lambdas, KB, OpenSearch)
- 3. Note the outputs (ALB URL, Knowledge Base ID, Data Source ID)
- 4. Upload UI files to S3
- 5. Upload your documents to the Knowledge Base
- KB ingestion triggers automatically via EventBridge
- 6. Deploy the agent to AgentCore
- Edit agent.env — set KNOWLEDGE_BASE_ID from CDK output (Step 3)
- 7. Update the proxy Lambda with the AgentCore ARN
- Copy the Agent ARN from agentcore deploy output, then:
- 8. Access the Chat UI — open the ALB URL from Step 3
- Project Structure
- Configuration
- Deploying Changes
- Key Design Decisions
- Cost (~$193/month baseline)
- Security
- Security Considerations for Deployment
- Production Hardening
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> User → ALB (OIDC

### Technology and requirements: Prerequisites

> AWS account with admin

### Limitations and security: Security

> See CONTRIBUTING for how

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 177,460 |
| HTML | 32,362 |
| Shell | 18,535 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs
- agents/map_agent/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, bedrock-agentcore, python-dotenv, requests, strands-agents
- lambda/create_aoss_index/requirements.txt (capture: captured) — dependency clues: opensearch-py, requests-aws4auth

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-29T20:16:44Z
- Last pushed: 2026-07-28T10:42:49Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-bedrock-agentcore-migration-agent)
- [README](https://github.com/aws-samples/sample-bedrock-agentcore-migration-agent/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-bedrock-agentcore-migration-agent/issues)
- [Releases](https://github.com/aws-samples/sample-bedrock-agentcore-migration-agent/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
