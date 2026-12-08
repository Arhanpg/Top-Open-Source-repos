# aws-samples/sample-aws-semantic-data-access-ai-agents

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-semantic-data-access-ai-agents](https://github.com/aws-samples/sample-aws-semantic-data-access-ai-agents)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-semantic-data-access-ai-agents/blob/main/README.md)
- README blob SHA: a5b5a807547ee6f6d2bb873687b6b2cfe0b2fba4
- README bytes captured: 20715
- README truncated at capture limit: False
- Repository ID: 1324528213
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T07:10:00+00:00

### Short excerpt (up to 300 words)

> **Conversation Memory**: Persistent chat cdk --version AWS CLI configured with See CONTRIBUTING for more

### README headings

- Semantic Data Access for AI Agents on AWS
- Project Structure
- Quick Start
- Prerequisites
- Verify Prerequisites (Run These First!)
- 1. Check Node.js version (must be 18+)
- Expected: v18.x.x or v20.x.x or higher
- 2. Check npm is available
- Expected: 9.x.x or higher
- 3. Check Docker is running
- 4. Check AWS credentials are configured
- Expected: JSON with Account, UserId, Arn (if you see an error, run 'aws configure')
- 5. Check AWS region is set correctly
- Expected: us-west-2 (or set it with: export AWS_REGION=us-west-2)
- 6. Check CDK is installed
- Expected: 2.x.x (if missing: npm install -g aws-cdk)
- 7. Store your account ID for later use
- Full Deployment (Both Stacks)
- Set your account ID (used in later commands)
- STEP 1: Deploy Data Stack (Kinesis, Firehose, S3, Glue, Athena)
- ✓ VERIFY: Check data stack deployed successfully
- Expected: CREATE_COMPLETE or UPDATE_COMPLETE
- STEP 2: Build Frontend FIRST (required before CDK deploy)
- ✓ VERIFY: Check build folder exists and has files
- STEP 3: Deploy Agent Stack (Cognito, Agent, MCP servers)
- ✓ VERIFY: Check agent stack deployed successfully
- Expected: CREATE_COMPLETE or UPDATE_COMPLETE
- STEP 4: Deploy Frontend with correct config from CloudFormation
- ✓ VERIFY: Get the CloudFront URL
- STEP 5: Create test user

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Conversation Memory**: Persistent chat

### Getting started and usage: 6. Check CDK is installed

> cdk --version

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 919,236 |
| TypeScript | 143,160 |
| Jupyter Notebook | 89,496 |
| HTML | 31,694 |
| Shell | 25,336 |
| CSS | 21,593 |
| Dockerfile | 15,605 |
| JavaScript | 2,026 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- agent-stack/aws-mcp-server-agentcore/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, bedrock-agentcore-starter-toolkit, boto3, certifi, httpx, loguru, lxml, markdownify, mcp, pydantic, python-dotenv, requests, typing-extensions, urllib3
- agent-stack/cdk/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @types/node, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- data-stack/consolidated-data-stack/package.json (capture: captured) — dependency clues: @aws-cdk/aws-lambda-python-alpha, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, typescript
- agent-stack/aws-mcp-server-agentcore/aws-dataprocessing-mcp-server/Dockerfile (capture: captured)
- agent-stack/aws-mcp-server-agentcore/aws-dataprocessing-mcp-server/pyproject.toml (capture: captured) — dependency clues: boto3, cachetools, loguru, mcp, pydantic, pyyaml, requests
- agent-stack/aws-mcp-server-agentcore/aws-documentation-mcp-server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-09-05T13:46:28Z
- Last pushed: 2026-12-02T06:40:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-semantic-data-access-ai-agents)
- [README](https://github.com/aws-samples/sample-aws-semantic-data-access-ai-agents/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-semantic-data-access-ai-agents/issues)
- [Releases](https://github.com/aws-samples/sample-aws-semantic-data-access-ai-agents/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
