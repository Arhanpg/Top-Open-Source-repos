# aws-samples/sample-kiro-cost-analyzer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-kiro-cost-analyzer](https://github.com/aws-samples/sample-kiro-cost-analyzer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-kiro-cost-analyzer/blob/main/README.md)
- README blob SHA: aecfee3ca794ad84cd368232b9be446b8ebda8f7
- README bytes captured: 11844
- README truncated at capture limit: False
- Repository ID: 1249522866
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:17:15+00:00

### Short excerpt (up to 300 words)

> **Dashboard and analytics** — Full component layout, the AWS CLI configured with Please report security issues

### README headings

- Kiro Cost Analyzer
- Features
- Stack
- Architecture
- Install
- Prerequisites
- Deploy
- First deploy — generates the gitignored samconfig.toml interactively.
- Answer "yes" to "Save arguments to configuration file".
- After the first deploy, samconfig.toml exists and the make targets work:
- Verify deployment
- Expected: CREATE_COMPLETE
- Print the CloudFront domain
- Local development
- Uninstall
- 1. Empty the data bucket (required before stack deletion)
- 2. Empty the website bucket
- 3. Empty the logs bucket
- 4. Delete the CloudFormation stack
- 5. (Optional) Delete the Amazon Bedrock AgentCore agent
- 6. (Optional) Delete the cross-account role stack in the source account
- 7. (Optional) Delete the Identity Store role stack in the IDC account
- Tests
- Backend (Python)
- Frontend (TypeScript)
- What this sample demonstrates
- Built with Kiro
- Documentation
- Contributing
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> **Dashboard and analytics** —

### Architecture and design: Architecture

> Full component layout, the

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> Please report security issues

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,564,296 |
| TypeScript | 663,743 |
| Makefile | 15,669 |
| JavaScript | 6,628 |
| CSS | 1,850 |
| HTML | 581 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- backend/requirements.txt (capture: captured) — dependency clues: boto3, requests
- etl/requirements.txt (capture: captured) — dependency clues: boto3, requests
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @eslint/js, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/d3-scale, @types/d3-selection, @types/d3-shape, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, amazon-cognito-identity-js, d3-scale, d3-selection, d3-shape, eslint, eslint-plugin-react-hooks
- agent/app/GitCorrelationAgent/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, bedrock-agentcore-starter-toolkit, pydantic, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 4
- Last updated: 2026-10-21T13:17:05Z
- Last pushed: 2026-12-06T01:33:45Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-kiro-cost-analyzer)
- [README](https://github.com/aws-samples/sample-kiro-cost-analyzer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-kiro-cost-analyzer/issues)
- [Releases](https://github.com/aws-samples/sample-kiro-cost-analyzer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
