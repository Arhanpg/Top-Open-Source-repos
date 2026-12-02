# SAP/aas-mcp-server

- Company: SAP
- GitHub account: [SAP](https://github.com/SAP)
- Repository: https://github.com/SAP/aas-mcp-server
- Default branch inspected: main
- Repository ID: 1237483517
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary package/build metadata and selected implementation files inspected; no build, tests, device/host integration, cloud API call, deployment or runtime validation executed.
- Confidence: high for README/source-described features and identified implementation gaps; medium for compatibility interpretation.

## Project purpose

SAP AAS MCP Server is an OpenAPI-to-Model Context Protocol bridge for Asset Administration Shell APIs. It turns configured AAS OpenAPI specifications and backend endpoint definitions into MCP tools that LLM clients can use to interact with an AAS-compliant backend.

## Why this project is used

Digital-twin and Industry 4.0 teams use it to let MCP-compatible AI clients discover and invoke selected Asset Administration Shell API operations without writing a custom MCP server for each AAS backend implementation.

## Core features

- **OpenAPI-to-MCP tool generation:** The server processes configured AAS OpenAPI specifications, applies optional overlays and schema flattening, then generates FastMCP tools from the resulting API definitions.
- **Official and implementation-specific spec intersection:** A component can configure an official AAS API spec plus an implementation-specific spec; only operations present in both are exposed to clients.
- **Safety-focused tool curation:** The curation layer supports an allowlist of method/path pairs, wildcard rules, operation-ID aliases and pagination-limit capping; its default allowlist is restricted to GET `/shells`.
- **Read-only by default:** Write operations (POST/PUT/PATCH/DELETE) are blocked unless explicitly enabled with the write configuration/environment setting and corresponding curation rules.
- **Multiple MCP transports:** The CLI supports stdio for local use and HTTP, SSE and streamable HTTP transports for remote/client deployments.
- **OAuth 2.1 authorization-server proxy:** When configured with an upstream OIDC issuer/client, the server exposes MCP OAuth metadata, authorize/token/register/callback endpoints and proxies authorization to the upstream IdP.
- **Pluggable backend token strategies:** Backend requests can forward the inbound IdP token, exchange it using RFC 8693, use OAuth 2.0 client credentials, or omit Authorization for public/mTLS backends.
- **Audit logging and telemetry:** The server includes audit middleware for tool operations, OpenTelemetry tracing/metrics, log correlation and backend readiness/health checks.
- **Health and readiness endpoints:** HTTP deployments expose health/readiness endpoints and the CLI provides a healthcheck subcommand for container orchestration.
- **Container and client integration:** The README documents multi-architecture GHCR images and configuration examples for Claude Desktop, Claude Code, OpenCode and other MCP clients.

## Technology stack

- Languages: Python 3.12+, YAML configuration, OpenAPI JSON/YAML
- Frameworks/libraries: FastMCP; MCP Python SDK; OpenAPI specification tooling; HTTPX2; OIDCProxy/OAuth 2.1; OpenTelemetry
- Dependencies: cryptography >=42, fastmcp >=4.1,<5, httpx2 >=2.13.1,<3, mcp[cli] >=2.3,<3, oas-patch >=0.5.6,<1, py-key-value-aio[memory] >=0.5,<0.6, PyYAML >=6, optional Redis, optional asyncpg/PostgreSQL, optional OpenTelemetry OTLP exporter
- Build/package tools: Python packaging/setuptools; pip/uv; Docker/Buildx multi-architecture image; pytest/pytest-asyncio; Ruff; mypy
- Runtimes: Python >=3.12; Docker image available for linux/amd64 and linux/arm64
- Databases/storage: Optional Redis session/key-value store; Optional PostgreSQL via asyncpg; in-memory store is available
- Infrastructure: AAS backend such as SAP BNAC AAS Server, Eclipse BaSyx or FA³ST; AAS OpenAPI specifications from admin-shell-io/aas-specs-api; Optional OIDC identity provider; Optional OpenTelemetry collector/export endpoint
- Platforms: MCP clients over stdio/HTTP/SSE/streamable HTTP; Linux/amd64 and Linux/arm64 Docker deployments

## Setup and usage

- Obtain and bundle the required IDTA Part 2 AAS OpenAPI specifications from the `admin-shell-io/aas-specs-api` repository; the README documents use of Redocly CLI to create self-contained spec files.
- Create a `config.yaml` based on `config.yaml.template`, mapping each AAS component to its official spec, optional implementation-specific spec and tool curation allowlist.
- Run with Docker using `ghcr.io/sap/aas-mcp-server` and mount the configuration/spec directory, or install the Python package and invoke `aas-mcp-server --component ... --base-url ... --config ...`.
- Choose stdio for local MCP client use or configure HTTP/SSE/streamable HTTP with OAuth 2.1 when exposing the server remotely. Use an upstream IdP and select the appropriate backend token strategy for the AAS API.
- Keep write operations disabled unless specifically required; if enabled, explicitly configure the allowlist and validate the exposed operations. The default curation allowlist includes only GET `/shells`.
- README, pyproject.toml, server.py, spec_processor.py, tool_curation.py, backend_auth.py and cli.py were inspected; no install, MCP client connection, AAS backend request, auth flow, health probe or tool invocation was executed.

## Limitations and caveats

- The project is a bridge, not an AAS backend; a compatible AAS server, official OpenAPI specs and implementation-specific endpoint support are required.
- Tool exposure depends on the OpenAPI spec, optional implementation overlay, configuration allowlist and write-mode flags. A tool being generated does not prove that the backend implements the operation.
- Write operations can modify industrial/digital-twin data. They are disabled by default; enabling wildcard write curation (`*/*`) should be treated as high risk and restricted by identity, scope and backend policy.
- Remote HTTP transports require deliberate OAuth 2.1/IdP, token audience, backend token strategy, session-store and network configuration. Stdio mode is intended for local use and has different authentication assumptions.
- Redis/PostgreSQL and OpenTelemetry packages are optional extras; their presence in dependency options does not mean a default local deployment requires an external database or collector.
- No backend API calls, write operations, OAuth exchange, container deployment, MCP client invocation or security assessment were performed.

## Evidence and provenance

- Upstream README: https://github.com/SAP/aas-mcp-server/blob/main/README.md
- README blob SHA recorded in catalogue evidence: `7019a9976e6e14c05efd11d0bdf71acfdb79bf5c`
- Primary manifest/build resources inspected: pyproject.toml, config.yaml.template, Dockerfile, docker-compose.yml
- Selected implementation files inspected: README.md, pyproject.toml, config.yaml.template, src/aas_mcp_server/server.py, src/aas_mcp_server/spec_processor.py, src/aas_mcp_server/tool_curation.py, src/aas_mcp_server/backend_auth.py, src/aas_mcp_server/cli.py
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual README/manifest/selected-source review, not an exhaustive source-code, build, test, security, deployment or performance audit.
