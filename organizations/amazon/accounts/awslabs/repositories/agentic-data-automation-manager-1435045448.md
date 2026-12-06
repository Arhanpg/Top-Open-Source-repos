# awslabs/agentic-data-automation-manager

- Company: Amazon
- GitHub account: [https://github.com/awslabs](https://github.com/awslabs)
- Mapping status: official-directory-listed
- Repository: [awslabs/agentic-data-automation-manager](https://github.com/awslabs/agentic-data-automation-manager)
- Default branch: main
- README: [Open upstream README](https://github.com/awslabs/agentic-data-automation-manager/blob/main/README.md)
- README blob SHA: cd83a407c0a5dcfcc00947038b437a31dfc19efd
- README bytes captured: 21362
- README truncated at capture limit: False
- Repository ID: 1435045448
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T11:33:58+00:00

### Short excerpt (up to 300 words)

> uv pip install --python **Tools.** The agent gets An AWS account and .pre-commit-config.yaml runs ruff and

### README headings

- One MCP server. Two tools. All your connected data served securely.
- How it works
- Prerequisites
- Deploy
- Stages
- Connect Amazon Quick
- Database accounts
- User accounts
- Scanner accounts (minimum permissions)
- Add a data source engine
- Chat in the web console
- Services and cost
- Remove a deployment
- Tests
- install_cdk.sh creates .venv with uv; add the test requirements to it, from the repository root.
- Admin passwords for the test containers, generated into the git-ignored .env.test
- (none is written in the repository). The containers and the tests both read it.
- Lint and security scan
- Sample dataset
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install_cdk.sh creates .venv with uv; add the test requirements to it, from the repository root.

> uv pip install --python

### Architecture and design: How it works

> **Tools.** The agent gets

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Lint and security scan

> .pre-commit-config.yaml runs ruff and

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,205,982 |
| TypeScript | 106,342 |
| Shell | 15,640 |
| JavaScript | 3,312 |
| Dockerfile | 1,403 |
| HTML | 387 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, cdk-nag, constructs
- frontend/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- backend/src/pyproject.toml (capture: captured)
- frontend/src/adam_ui/package.json (capture: captured) — dependency clues: @eslint/js, @mantine/core, @mantine/hooks, @mantine/notifications, @tabler/icons-react, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, ag-grid-community, ag-grid-react, aws-amplify, echarts, echarts-for-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, eslint-plugin-security, globals, postcss
- backend/src/adam/agent_provider/agent_runtime/Dockerfile (capture: captured)
- backend/src/adam/agent_provider/agent_runtime/requirements.txt (capture: captured) — dependency clues: aws-opentelemetry-distro, bedrock-agentcore, boto3, cryptography, pyjwt, strands-agents

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 6
- Forks at capture: 1
- Last updated: 2026-10-30T21:20:01Z
- Last pushed: 2026-12-04T19:11:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/awslabs/agentic-data-automation-manager)
- [README](https://github.com/awslabs/agentic-data-automation-manager/blob/main/README.md)
- [Issues](https://github.com/awslabs/agentic-data-automation-manager/issues)
- [Releases](https://github.com/awslabs/agentic-data-automation-manager/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
