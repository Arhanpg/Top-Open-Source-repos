# aws-samples/sample-aws-ai-clinicalcompanion

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-ai-clinicalcompanion](https://github.com/aws-samples/sample-aws-ai-clinicalcompanion)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-ai-clinicalcompanion/blob/main/README.md)
- README blob SHA: 52c9653cb04516dc5e697d06457aad5b854ab168
- README bytes captured: 36406
- README truncated at capture limit: False
- Repository ID: 1436894220
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:20:48+00:00

### Short excerpt (up to 300 words)

> pip install boto3 opensearch-py ┌─────────────────────────────────────────────────────────────────────────────┐ │ Frontend (Vanilla AWS CLI v2, configured This sample uses **synthetic

### README headings

- ClinicalCompass
- Architecture
- Project Structure
- Prerequisites
- Install Python dependencies
- Install WebSocket authorizer Lambda dependencies (bundled for Lambda deployment)
- These are installed into the Lambda directory for CDK to package them.
- Target platform must be Linux x86_64 to match the Lambda runtime.
- Data Pipelines
- Deployment
- What CDK manages (incremental deploys with `cdk diff`)
- What scripts manage (runtime operations)
- Fresh deployment (from scratch)
- 1. Create deployment config
- Edit: set AWS_PROFILE, AWS_REGION, AWS_ACCOUNT_ID
- The CDK and AWS CLI commands below do not read config.py; point them at the same
- profile and region so everything deploys to the same account:
- 2. Deploy infrastructure
- ✅ Validate: the WebSocket API is up and rejects unauthenticated connections
- Expected: error: Unexpected server response: 401
- 3. Build and push the agent container (requires Docker running)
- ✅ Validate: check ECR image exists
- 4. Complete setup (configs, KBs, AgentCore memory, then runtime, data upload)
- ✅ Validate: check AgentCore runtime is active
- 5. Deploy frontend to CloudFront
- Access via CloudFront URL printed at the end
- 6. Create a Cognito user for login
- Running locally (development)
- Open http://localhost:8080
- Login with the Cognito user you created above

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Python dependencies

> pip install boto3 opensearch-py

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────────────┐ │ Frontend (Vanilla

### Technology and requirements: Prerequisites

> AWS CLI v2, configured

### Limitations and security: Security & Production Readiness

> This sample uses **synthetic

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 792,542 |
| JavaScript | 126,671 |
| TypeScript | 74,783 |
| CSS | 32,008 |
| HTML | 7,356 |
| Shell | 380 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: ag-ui-protocol, aws-opentelemetry-distro, bedrock-agentcore, boto3, opentelemetry-api, opentelemetry-sdk, python-dotenv, requests, strands-agents, urllib3
- docs/go.mod (capture: captured) — dependency clues: github.com/imfing/hextra
- frontend/package.json (capture: captured) — dependency clues: fast-check
- infra/package.json (capture: captured) — dependency clues: @aws-cdk/aws-bedrock-agentcore-alpha, @cdklabs/generative-ai-cdk-constructs, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, ts-jest, typescript
- backend/lambda/requirements.txt (capture: captured) — dependency clues: boto3, botocore, pydantic, python-dotenv, requests, urllib3
- backend/lambda/websocket_authorizer/requirements.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-05T11:59:56Z
- Last pushed: 2026-11-14T04:46:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-ai-clinicalcompanion)
- [README](https://github.com/aws-samples/sample-aws-ai-clinicalcompanion/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-ai-clinicalcompanion/issues)
- [Releases](https://github.com/aws-samples/sample-aws-ai-clinicalcompanion/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
