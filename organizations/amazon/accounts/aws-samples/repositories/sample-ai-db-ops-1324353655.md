# aws-samples/sample-ai-db-ops

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ai-db-ops](https://github.com/aws-samples/sample-ai-db-ops)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ai-db-ops/blob/main/README.md)
- README blob SHA: 286e33e19e745a6ab4736a1432a0edbc0df54192
- README bytes captured: 28124
- README truncated at capture limit: False
- Repository ID: 1324353655
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T03:41:37+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────────────────────────────────────────────────┐ │ Next.js UI AWS credentials for account All databases live in

### README headings

- 🎮 Agentic DB Ops
- Architecture
- Quick Start
- Prerequisites
- 1. Deploy infrastructure
- 2. Deploy agents to AgentCore
- From CF stack outputs
- Optional, only if you have a MySQL cluster:
- export MYSQL_SECRET_ARN="<your-mysql-secret-arn>"
- or, deploy only what you have credentials for:
- SQL Server on EC2
- Required, and must be true: pymssql cannot verify the server certificate
- (see "Encryption in transit" under the SQL Server agent below).
- Review the plan first; it prints the resolved account and arguments.
- Then permit the AgentCore runtime change.
- Read-only runtimes for AWS DevOps Agent
- Execution roles (once)
- Configure each agent once with `agentcore configure -n <name>_readonly -er <role ARN> ...`,
- then deploy:
- 3. Configure and start the UI
- Edit .env.local and paste the runtime ARNs you captured above.
- UI runs at http://localhost:3001
- 4. Run E2E tests (optional)
- Configuration Reference
- Encryption in transit
- Recommended: verify the certificate and hostname.
- Or, to get started quickly: encrypted but unverified.
- Capabilities
- 🐘 PostgreSQL Agent — 31 tools
- 🐬 MySQL Agent — 24 tools

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────┐ │ Next.js UI

### Technology and requirements: Prerequisites

> AWS credentials for account

### Limitations and security: Security Posture

> All databases live in

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,048,996 |
| TypeScript | 303,812 |
| Shell | 44,026 |
| Dockerfile | 3,713 |
| CSS | 2,898 |
| JavaScript | 1,508 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: aiohttp, boto3, hypothesis, markdown, mcp, oracledb, psycopg2-binary, pydantic, pydantic-settings, pymysql, pytest, python-multipart, pyyaml, redis, ruff, strands-agents
- requirements.txt (capture: captured) — dependency clues: aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anyio, attrs, boto3, botocore, certifi, cffi, click, cryptography, docstring-parser, frozenlist, h11, httpcore, httpx, httpx-sse, idna, jmespath
- ui/package.json (capture: captured) — dependency clues: @aws-sdk/client-bedrock-agent-runtime, @aws-sdk/client-s3, @aws-sdk/s3-request-presigner, @codemirror/lang-json, @codemirror/lang-sql, @codemirror/state, @codemirror/view, @dnd-kit/core, @dnd-kit/sortable, @dnd-kit/utilities, @types/node, @types/react, @uiw/react-codemirror, @xyflow/react, autoprefixer, next, postcss, react, react-dom, swr
- deploy/dynamodb_agent/requirements.txt (capture: captured) — dependency clues: aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anyio, attrs, bedrock-agentcore, boto3, botocore, certifi, cffi, click, cryptography, docstring-parser, frozenlist, h11, httpcore, httpx, httpx-sse, idna
- deploy/mysql_agent/requirements.txt (capture: captured) — dependency clues: aiohappyeyeballs, aiohttp, aiosignal, annotated-types, anyio, attrs, bedrock-agentcore, boto3, botocore, certifi, cffi, click, cryptography, docstring-parser, frozenlist, h11, httpcore, httpx, httpx-sse, idna

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-23T14:34:05Z
- Last pushed: 2026-11-01T22:26:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ai-db-ops)
- [README](https://github.com/aws-samples/sample-ai-db-ops/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ai-db-ops/issues)
- [Releases](https://github.com/aws-samples/sample-ai-db-ops/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
