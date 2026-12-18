---
repository: hindsightai/hindsight
url: https://github.com/hindsightai/hindsight
category: ai-agents-agentic-systems
subcategory: agent-memory
discovery_date: 2026-12-18
audit_status: batch2_verified
audit_date: 2026-12-18
verification_scope: README, MIT LICENSE, SECURITY.md, API package metadata, MCP authentication, tenant extension and embedded-server binding inspected
---

# hindsightai/hindsight

**GitHub:** [https://github.com/hindsightai/hindsight](https://github.com/hindsightai/hindsight)  
**Category:** AI agents and agentic systems / long-term agent memory  
**Default branch:** `main`  
**Repository metadata at review:** 74,692 stars; MIT licence; latest push 2026-12-18.  
**Audit status:** New discovery; manual static review of memory architecture, package requirements, MCP authentication and server binding. No memory service or database was deployed.

## Technology stack

- Python packages in a uv workspace, with API, server, client, embedded and MCP components.
- PostgreSQL and pgvector for persistent memory; embedded PostgreSQL and local/embedded deployment options are also documented.
- FastAPI/Uvicorn HTTP API and FastMCP MCP integration.
- Optional local ML/LLM extras and provider-specific APIs for memory retain/recall/reflect operations.
- Integrations for agent frameworks and coding assistants.

## Core features

- Temporal, semantic and entity memory designed to help agents learn rather than only retrieve raw chat history.
- Retain, recall and reflect operations over memory banks.
- Mental models and pages for structured entity/user knowledge.
- API, MCP and local client integrations.
- Multi-tenant extension model with tenant schema selection and per-bank access boundaries.

## Source-level review observations

- The standard API package README lists HINDSIGHT_API_HOST default as 0.0.0.0; it explicitly shows 127.0.0.1 as a localhost-only override. An embedded Python Server class defaults to 127.0.0.1, so binding behavior differs by entry point.
- The MCP module supports a legacy MCP_AUTH_TOKEN and a tenant extension; the tenant extension is not enabled by default and must be configured for API-key and database-schema tenant isolation.
- TenantExtension authenticates request context and returns the PostgreSQL schema for tenant-scoped operations.
- The API package pins a minimum FastMCP version whose manifest comments cite fixes for SSRF/path traversal, OAuth confused deputy and command injection.
- The main service and MCP server accept model/provider credentials and process long-lived private memory; logs, database backups and MCP access should be treated as sensitive personal data.

## Security and deployment considerations

- Before exposing the standard API on a network, configure tenant/API-key authentication, set explicit allowed origins/proxy headers, and restrict firewall/network access. Do not assume the embedded Server object's localhost default applies to the standard CLI/container deployment.
- For multi-tenant use, enable and configure a tenant extension and verify that bank/schema authorization is enforced on every API and MCP route.
- Use least-privilege PostgreSQL roles and protect database backups; agent memory can contain personal, operational and credential-adjacent content.
- Remote model-provider keys and MCP legacy tokens must be protected from logs and other processes.
- No confirmed vulnerability was established by the selected static review.

## Evidence and review boundary

- [README](https://github.com/hindsightai/hindsight/blob/main/README.md)
- [MIT LICENSE](https://github.com/hindsightai/hindsight/blob/main/LICENSE)
- [SECURITY.md](https://github.com/hindsightai/hindsight/blob/main/SECURITY.md)
- [API package README](https://github.com/hindsightai/hindsight/blob/main/hindsight-api-slim/README.md)
- [API package manifest](https://github.com/hindsightai/hindsight/blob/main/hindsight-api-slim/pyproject.toml)
- [MCP API and legacy token handling](https://github.com/hindsightai/hindsight/blob/main/hindsight-api-slim/hindsight_api/api/mcp.py)
- [Tenant/API-key extension](https://github.com/hindsightai/hindsight/blob/main/hindsight-api-slim/hindsight_api/extensions/tenant.py)
- [Embedded server binding](https://github.com/hindsightai/hindsight/blob/main/hindsight-all/hindsight/server.py)

No installation, database, API binding, MCP request, multi-tenant test, memory workflow, provider call, benchmark or security test was performed.
