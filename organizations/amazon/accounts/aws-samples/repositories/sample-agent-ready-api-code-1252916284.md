# aws-samples/sample-agent-ready-api-code

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agent-ready-api-code](https://github.com/aws-samples/sample-agent-ready-api-code)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agent-ready-api-code/blob/main/README.md)
- README blob SHA: f6e3de4630282f8f0ddd0011ff3dab92b1d4624d
- README bytes captured: 3802
- README truncated at capture limit: False
- Repository ID: 1252916284
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T13:46:21+00:00

### Short excerpt (up to 300 words)

> Python 3.11+ AWS credentials

### README headings

- Agent-Ready API Code
- Structure
- Quick Start
- 1. Validate your schema
- 2. Approach A — Amazon Bedrock Agent
- 1. Create IAM roles using the example policies in iam/
- - Agent role:  iam/agent-role.json  (BedrockAgentRole)
- - Lambda role: iam/lambda-execution-role.json  (LambdaExecutionRole)
- These are sample policies for demonstration purposes only.
- Update them to match your environment and access requirements.
- Replace REGION, 123456789012, and MODEL_ID with your actual values.
- For MODEL_ID, use the foundation model you enabled in Amazon Bedrock
- (e.g., anthropic.claude-3-5-sonnet-20241022-v2:0 or amazon.nova-pro-v1:0).
- 2. Deploy the Lambda function (lambda_handler.py) with the Lambda execution role
- 3. Upload openapi_schema.yaml to S3
- 4. Create the agent:
- 3. Approach B — Strands Agent
- Run interactively
- Prerequisites
- Customizing for your API
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Python 3.11+ AWS credentials

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 20,858 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, httpx, pyyaml, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-04T07:08:45Z
- Last pushed: 2026-06-04T07:08:41Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agent-ready-api-code)
- [README](https://github.com/aws-samples/sample-agent-ready-api-code/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agent-ready-api-code/issues)
- [Releases](https://github.com/aws-samples/sample-agent-ready-api-code/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
