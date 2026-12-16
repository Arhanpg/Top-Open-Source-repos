# aws-samples/sample-pellier-agentic-search-apg

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pellier-agentic-search-apg](https://github.com/aws-samples/sample-pellier-agentic-search-apg)
- Default branch: governed
- README: [Open upstream README](https://github.com/aws-samples/sample-pellier-agentic-search-apg/blob/governed/README.md)
- README blob SHA: f67fdcb97d554c38d115dcc51fa7b4ff211b63ce
- README bytes captured: 21250
- README truncated at capture limit: False
- Repository ID: 1055140098
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Pellier: agentic AI search on Amazon Aurora PostgreSQL and Amazon Bedrock AgentCore. Builders' Session on main; the governed DAT416 workshop on governed.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T05:47:16+00:00

### Short excerpt (up to 300 words)

> flowchart LR shopper["Shopper<br/>Ask Pellier"] This is an educational

### README headings

- Pellier: governed agentic AI search
- What Pellier is
- The four labs
- Architecture
- Retrieval and factual answers
- Identity, approval and memory
- Evidence and its limits
- Amazon Aurora and Amazon RDS for PostgreSQL
- Run it
- In the workshop
- Locally
- 1. Backend environment
- 2. Into an existing, empty database: schema, the 50,000-product catalog
- (from its committed embeddings) and the seed data
- 3. API on 127.0.0.1:8003 and the app on http://127.0.0.1:5173, with hot reload
- In your AWS account
- What it costs
- Take it home
- Repository layout
- Tests
- Optional: join live stock with data lake files
- Security and responsible use
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> flowchart LR shopper["Shopper<br/>Ask Pellier"]

### Limitations and security: Security and responsible use

> This is an educational

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 6,880,567 |
| TypeScript | 1,858,864 |
| Shell | 351,637 |
| PLpgSQL | 267,689 |
| CSS | 207,036 |
| JavaScript | 16,503 |
| HTML | 10,642 |
| Cedar | 4,149 |
| jq | 1,480 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pellier/backend/pyproject.toml (capture: captured) — dependency clues: PyJWT, aws-opentelemetry-distro, bedrock-agentcore, httpx, mcp, strands-agents
- pellier/backend/requirements.txt (capture: captured) — dependency clues: PyJWT, aiohttp, bedrock-agentcore, boto3, botocore, cedarpy, cryptography, defusedxml, fastapi, httpx, httpx2, mcp, multidict, numpy, opentelemetry-api, pgvector, psycopg, pydantic, pydantic-settings, pytest
- pellier/frontend/package.json (capture: captured) — dependency clues: @fontsource-variable/fraunces, @fontsource-variable/jetbrains-mono, @fontsource/instrument-sans, @playwright/test, @radix-ui/react-dropdown-menu, @radix-ui/react-switch, @radix-ui/react-toggle-group, @testing-library/jest-dom, @testing-library/react, @testing-library/user-event, @types/node, @types/react, @types/react-dom, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, @vitejs/plugin-react, autoprefixer, axe-core, baseline-browser-mapping, class-variance-authority
- scripts/deploy/requirements.txt (capture: captured) — dependency clues: bedrock-agentcore, boto3, mcp, strands-agents
- scripts/deploy/agentcore-cdk-0.29.0/package.json (capture: captured) — dependency clues: @aws/agentcore-cdk, @types/jest, @types/node, aws-cdk, aws-cdk-lib, constructs, jest, prettier, ts-jest, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 15
- Forks at capture: 6
- Last updated: 2026-12-02T17:34:01Z
- Last pushed: 2026-12-13T13:21:39Z
- Topics: agentcore, amazon-bedrock, aurora-postgresql, aws-reinvent, cedar, hybrid-search, pgvector, strands-agents

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pellier-agentic-search-apg)
- [README](https://github.com/aws-samples/sample-pellier-agentic-search-apg/blob/governed/README.md)
- [Issues](https://github.com/aws-samples/sample-pellier-agentic-search-apg/issues)
- [Releases](https://github.com/aws-samples/sample-pellier-agentic-search-apg/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
