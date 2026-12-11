# aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore](https://github.com/aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore/blob/main/README.md)
- README blob SHA: b4c8dce45d5b8e20774d2c4cdff8b7bbe78c5f97
- README bytes captured: 10132
- README truncated at capture limit: False
- Repository ID: 1203023792
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:00:59+00:00

### Short excerpt (up to 300 words)

> pip3.13 install -r requirements.txt Python 3.13 Docker (running

### README headings

- SQL to ER Diagram Generator
- Architecture
- Sample Output
- What's Working
- Project Structure
- Prerequisites
- Setup
- Create and activate a virtual environment
- Install dependencies
- Deployment Order
- 1. Cognito OAuth
- Get the token URL from SSM
- Test DNS resolution
- Or test the endpoint directly (should return 400 without credentials, not DNS error)
- 2. AgentCore Memory
- 3. S3 Bucket
- 4. AgentCore Runtime
- 5. Deploy Trigger Lambda
- Testing End-to-End
- Verifying the Mermaid Diagram
- Automatic verification (during deployment)
- Manual verification
- List generated diagrams
- Download the latest file (replace filename as shown in the listing)
- Cleanup
- Delete all AWS resources
- Preview what would be deleted (no changes made)
- Delete all resources (keeps the S3 bucket)
- Delete all resources AND empty/delete the S3 bucket
- Deactivate virtual environment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install dependencies

> pip3.13 install -r requirements.txt

### Technology and requirements: Prerequisites

> Python 3.13 Docker (running

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 260,381 |
| Shell | 3,792 |
| Mermaid | 1,086 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, requests, strands-agents
- sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, bedrock-agentcore-starter-toolkit, boto3, botocore, requests, strands-agents
- codex-SQLtoERdiag-MCP/lambda-layers/pymysql/requirements.txt (capture: captured) — dependency clues: PyMySQL
- codex-SQLtoERdiag-MCP/mcp/mysql-er-diagram/pyproject.toml (capture: captured) — dependency clues: PyMySQL, boto3, mcp
- codex-SQLtoERdiag-MCP/mcp/mysql-er-diagram/requirements.txt (capture: captured) — dependency clues: PyMySQL, boto3, mcp

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2026-09-22T22:54:42Z
- Last pushed: 2026-08-03T20:11:08Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore)
- [README](https://github.com/aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore/issues)
- [Releases](https://github.com/aws-samples/sample-to-create-mermaid-entity-diagrams-from-sql-using-agentic-ai-on-agentcore/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
