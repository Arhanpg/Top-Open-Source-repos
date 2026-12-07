# aws-samples/sample-agentcore-launchpad

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-agentcore-launchpad](https://github.com/aws-samples/sample-agentcore-launchpad)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-agentcore-launchpad/blob/main/README.md)
- README blob SHA: e7b837599f66c4020a74102feb647e103fcd8817
- README bytes captured: 17121
- README truncated at capture limit: False
- Repository ID: 1323656635
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:16:47+00:00

### Short excerpt (up to 300 words)

> cd backend && uv AWS account with Bedrock See CONTRIBUTING and SECURITY

### README headings

- AgentCore Launchpad
- What it is
- Quickstart (~10 minutes)
- Prerequisites
- 1. Install dependencies
- 2. Bootstrap shared infra + AgentCore singletons
- 3. Run locally
- 4. Create your first agent
- → 202 {"agent": {...}, "job_id": "…", "deployment_id": "…"}
- 5. Chat with it
- → {"id": "…", "prefix": "lp_live_…", "key": "lp_live_<shown-once>"}
- → {"agent":"hr-assistant","text":"…","session_id":"…","latency_ms":…}
- Start and stop
- Background development mode
- Local production mode
- Stop the stack
- Repo layout
- Docs
- Cost notes
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 1. Install dependencies

> cd backend && uv

### Technology and requirements: Prerequisites

> AWS account with Bedrock

### Limitations and security: Security

> See CONTRIBUTING and SECURITY

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 16,204,834 |
| TypeScript | 9,825,315 |
| CSS | 629,056 |
| JavaScript | 218,249 |
| Go Template | 179,702 |
| HTML | 99,251 |
| Shell | 56,781 |
| Dockerfile | 6,212 |
| Makefile | 284 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- backend/pyproject.toml (capture: captured) — dependency clues: authlib, bedrock-agentcore, boto3, claude-agent-sdk, fastapi, pillow, pip, playwright, pydantic-settings, pypdf, python3-saml, pyyaml, sqlalchemy, uvicorn
- frontend/package.json (capture: captured) — dependency clues: @babel/runtime, @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @eslint/js, @fontsource-variable/archivo, @fontsource/ibm-plex-mono, @monaco-editor/react, @types/papaparse, @types/react, @types/react-dom, @vitejs/plugin-react, @xyflow/react, bedrock-agentcore, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, i18next, i18next-browser-languagedetector
- infra/pyproject.toml (capture: captured) — dependency clues: aws-cdk-lib, constructs
- scripts/exec-image/Dockerfile (capture: captured)
- samples/byoc/hello-container/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 28
- Forks at capture: 16
- Last updated: 2026-11-22T03:45:17Z
- Last pushed: 2026-12-06T03:33:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-agentcore-launchpad)
- [README](https://github.com/aws-samples/sample-agentcore-launchpad/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-agentcore-launchpad/issues)
- [Releases](https://github.com/aws-samples/sample-agentcore-launchpad/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
