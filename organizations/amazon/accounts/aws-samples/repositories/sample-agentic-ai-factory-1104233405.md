# aws-samples/sample-agentic-ai-factory

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentic-ai-factory](https://github.com/aws-samples/sample-agentic-ai-factory)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentic-ai-factory/blob/main/README.md)
- README blob SHA: f3d87bcf0c510896eb280b3cc5dbf9938aa18814
- README bytes captured: 5475
- README truncated at capture limit: False
- Repository ID: 1104233405
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:41:34+00:00

### Short excerpt (up to 300 words)

> 3-layer architecture: **Service Layer**: AWS CLI configured with 1. **Knowledge Base Data

### README headings

- Agentic AI Factory
- Architecture
- Prerequisites
- Deployment
- 🚀 Quick Start (5 minutes)
- 1. Configure
- Edit backend/.env with your AWS account and admin credentials
- 2. Deploy
- 📚 Full Documentation
- Common Deployment Commands
- Deploy everything (frontend + backend)
- Deploy with AWS profile
- Deploy backend only
- Deploy specific stack
- Get help
- What Gets Deployed
- First Time Setup
- Optional SSM Parameters
- Confluence Integration (Optional)
- Only required if using Confluence integration
- Resource Naming
- Known Issues
- CI/CD
- Cleanup
- Delete All Resources
- 1. Delete Bedrock AgentCore agents (via console or CLI)
- 2. Delete CloudFormation stacks
- 3. Clean local build artifacts
- Documentation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 3-layer architecture: **Service Layer**:

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Known Issues

> 1. **Knowledge Base Data

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 697,837 |
| Rich Text Format | 476,554 |
| HTML | 372,553 |
| Python | 253,631 |
| CSS | 48,140 |
| Shell | 38,355 |
| Dockerfile | 2,742 |
| JavaScript | 793 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: concurrently, esbuild, husky, lint-staged
- backend/package.json (capture: captured) — dependency clues: @aws-cdk/aws-appsync-alpha, @aws-cdk/aws-bedrock-agentcore-alpha, @aws-cdk/aws-lambda-python-alpha, @aws-crypto/sha256-js, @aws-sdk/client-bedrock-agentcore, @aws-sdk/client-cognito-identity-provider, @aws-sdk/client-dynamodb, @aws-sdk/client-eventbridge, @aws-sdk/client-s3, @aws-sdk/client-sqs, @aws-sdk/client-ssm, @aws-sdk/credential-provider-node, @aws-sdk/lib-dynamodb, @aws-sdk/s3-request-presigner, @aws-sdk/signature-v4, @smithy/protocol-http, @types/aws-lambda, @types/jest, @types/jsonwebtoken, @types/node
- frontend/package.json (capture: captured) — dependency clues: @aws-amplify/ui-react, @radix-ui/react-accordion, @radix-ui/react-alert-dialog, @radix-ui/react-aspect-ratio, @radix-ui/react-avatar, @radix-ui/react-checkbox, @radix-ui/react-collapsible, @radix-ui/react-context-menu, @radix-ui/react-dialog, @radix-ui/react-dropdown-menu, @radix-ui/react-hover-card, @radix-ui/react-label, @radix-ui/react-menubar, @radix-ui/react-navigation-menu, @radix-ui/react-popover, @radix-ui/react-progress, @radix-ui/react-radio-group, @radix-ui/react-scroll-area, @radix-ui/react-select, @radix-ui/react-separator
- arbiter/fabricator/requirements.txt (capture: captured) — dependency clues: boto3, strands-agents, strands-agents-tools
- arbiter/supervisor/requirements.txt (capture: captured) — dependency clues: boto3
- arbiter/workerWrapper/requirements.txt (capture: captured) — dependency clues: boto3, strands-agents, strands-agents-tools

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 20
- Forks at capture: 7
- Last updated: 2026-10-18T01:19:09Z
- Last pushed: 2026-11-19T23:45:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentic-ai-factory)
- [README](https://github.com/aws-samples/sample-agentic-ai-factory/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentic-ai-factory/issues)
- [Releases](https://github.com/aws-samples/sample-agentic-ai-factory/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
