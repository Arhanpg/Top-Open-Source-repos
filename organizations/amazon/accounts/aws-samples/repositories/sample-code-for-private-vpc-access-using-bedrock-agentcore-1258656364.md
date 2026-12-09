# aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore](https://github.com/aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore/blob/main/README.md)
- README blob SHA: fa5e529a1b946b7d0ed8b48f876e67b1d5f94ffd
- README bytes captured: 23740
- README truncated at capture limit: False
- Repository ID: 1258656364
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:08:25+00:00

### Short excerpt (up to 300 words)

> python3 -c " import flowchart LR Cognito["🔐 Amazon IAM permissions for: CDK, See CONTRIBUTING for more

### README headings

- Accessing Private VPC Resources with AI Agents Using Amazon Bedrock AgentCore
- Table of Contents
- 1. Architecture
- 2. Prerequisites
- 2.1 Required Tools
- 2.2 AWS Account Requirements
- 2.3 AWS Credentials Configuration
- Option A: Named profile (recommended — no credential leakage, multi-account safe)
- Option B: aws configure (sets persistent defaults in ~/.aws/credentials)
- Prompts: Access Key ID, Secret Access Key, Region (us-east-1), Output (json)
- Verify (whichever method you chose)
- 3. Environment Setup
- 3.1 Conda
- --file: path to environment definition
- Creates env named 'ads-mcp-agent' as defined in environment.yml
- Activate the environment
- Verify installation
- 3.2 Option B: pip + venv (Fallback)
- Activate
- venv\Scripts\activate           # Windows
- You need to run following command to install PostgreSQL client separately for your OS.
- macOS
- Ubuntu/Debian
- Amazon Linux
- 3.3 Session Manager Plugin
- Verify (all platforms)
- 4. Step-by-Step Deployment
- 4.0 Step 0: Availability Zone Configuration & Pre-Deployment Checks
- Pre-Deployment Check
- Availability Zone Configuration

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Verify installation

> python3 -c " import

### Architecture and design: 1. Architecture

> flowchart LR Cognito["🔐 Amazon

### Technology and requirements: 2.2 AWS Account Requirements

> IAM permissions for: CDK,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 48,100 |
| TypeScript | 8,738 |
| Shell | 7,584 |
| PLpgSQL | 1,755 |
| JavaScript | 284 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @cdklabs/generative-ai-cdk-constructs, @types/node, aws-cdk, aws-cdk-lib, constructs, typescript
- pyproject.toml (capture: captured)
- langraph/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, langchain-aws, langgraph, requests, starlette, uvicorn
- mcp-server/requirements.txt (capture: captured) — dependency clues: asyncpg, boto3, mcp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 1
- Last updated: 2026-07-17T02:18:15Z
- Last pushed: 2026-07-17T02:18:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore)
- [README](https://github.com/aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-private-vpc-access-using-bedrock-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
