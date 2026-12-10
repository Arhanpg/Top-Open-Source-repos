# aws-samples/sample-partner-solution-scoping-engine

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-partner-solution-scoping-engine](https://github.com/aws-samples/sample-partner-solution-scoping-engine)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-partner-solution-scoping-engine/blob/main/README.md)
- README blob SHA: 01d5e12c091b0e307a88b3b132234585b89df782
- README bytes captured: 6810
- README truncated at capture limit: False
- Repository ID: 1230459799
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:02:38+00:00

### Short excerpt (up to 300 words)

> **Conversational Solution Design** — ┌─────────────┐ ┌─────────────────┐ ┌──────────────────────────┐ │ AWS Account with Bedrock See CONTRIBUTING for reporting

### README headings

- Partner Solution Scoping Engine for AWS
- Key Features
- Architecture
- Prerequisites
- Quick Start (Local Development)
- 1. Clone the repo
- 2. Set up backend
- Edit config.json with your AWS region, Cognito settings, etc.
- 3. Set up MCP servers (repeat for each server in mcp_servers/src/*)
- 4. Set up frontend
- 5. Start services
- Production Deployment
- Documentation
- Configuration
- Project Structure
- Contributing
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Conversational Solution Design** —

### Architecture and design: Architecture

> ┌─────────────┐ ┌─────────────────┐ ┌──────────────────────────┐ │

### Technology and requirements: Prerequisites

> AWS Account with Bedrock

### Limitations and security: Security

> See CONTRIBUTING for reporting

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 4,466,762 |
| JavaScript | 534,432 |
| HTML | 167,656 |
| Shell | 59,207 |
| Dockerfile | 11,244 |
| CSS | 8,223 |
| SCSS | 774 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- backend/pyproject.toml (capture: captured) — dependency clues: Flask, Flask-Cors, Flask-SQLAlchemy, Flask-WTF, PyMySQL, aiohttp, authlib, boto3, cachetools, cryptography, fastmcp, flask-session, gunicorn, nova-act, pyjwt, python-dotenv, redis, requests, requests-auth-aws-sigv4, selenium
- frontend/package.json (capture: captured) — dependency clues: @cloudscape-design/components, @cloudscape-design/design-tokens, @cloudscape-design/global-styles, @eslint/js, @playwright/test, @testing-library/dom, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/react, @types/react-dom, @vitejs/plugin-react, @vitest/coverage-v8, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, jsdom, mammoth, msw
- cloudformation/checks/pyproject.toml (capture: captured) — dependency clues: cfn-lint
- mcp_servers/src/apn-funding-wizard-mcp-server/pyproject.toml (capture: captured) — dependency clues: boto3, loguru, mcp, pydantic
- mcp_servers/src/aws-cloudformation-generation-mcp-server/Dockerfile (capture: captured)
- mcp_servers/src/aws-cloudformation-generation-mcp-server/pyproject.toml (capture: captured) — dependency clues: bandit, boto3, botocore, checkov, jschema-to-python, loguru, mcp, pydantic, pyyaml, sarif-om

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-11-17T16:54:34Z
- Last pushed: 2026-12-03T02:42:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-partner-solution-scoping-engine)
- [README](https://github.com/aws-samples/sample-partner-solution-scoping-engine/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-partner-solution-scoping-engine/issues)
- [Releases](https://github.com/aws-samples/sample-partner-solution-scoping-engine/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
