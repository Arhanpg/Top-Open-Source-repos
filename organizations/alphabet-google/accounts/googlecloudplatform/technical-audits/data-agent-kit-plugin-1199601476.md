# GoogleCloudPlatform/data-agent-kit-plugin

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/data-agent-kit-plugin
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:01:10+00:00

## Project purpose

Data Agent Kit is a **free** plugin that connects your coding agent to 15+ Google Data Cloud services, including BigQuery, Cloud Storage, Spanner, AlloyDB, Managed Service for Apache Spark, and Knowledge Catalog.

## Why this project is used

Your entire data stack in your favorite agentic tool.

## Core features

- **Data engineering:** Build pipelines that turn source data into: **Data engineering:** Build pipelines that turn source data into
  - Evidence: README.md#Features and Common Uses
- **Data science:** Develop experiments in Jupyter notebooks on local Python or: **Data science:** Develop experiments in Jupyter notebooks on local Python or
  - Evidence: README.md#Features and Common Uses
- **Data analysis:** Explore data across BigQuery, AlloyDB, and Cloud SQL. Find: **Data analysis:** Explore data across BigQuery, AlloyDB, and Cloud SQL. Find
  - Evidence: README.md#Features and Common Uses

## Technology stack

- Languages: Python, JavaScript, TypeScript, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: @modelcontextprotocol/sdk, @types/node, esbuild, ps-list, tsx, typescript, zod
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mcp/server.ts, skills/gcp-managed-airflow-recommendations/scripts/lib/__init__.py, skills/gcp-managed-airflow-recommendations/scripts/lib/flagutils.py, skills/gcp-managed-airflow-recommendations/scripts/lib/monitoring.py

## Setup and usage

- Installation: agy plugin install https://github.com/GoogleCloudPlatform/data-agent-kit-plugin
- Installation: claude plugin marketplace add https://github.com/GoogleCloudPlatform/data-agent-kit-plugin
- Installation: claude plugin install dak@dak-marketplace
- Installation: codex plugin marketplace add GoogleCloudPlatform/data-agent-kit-plugin
- Installation: codex plugin add dak@dak-marketplace
- Installation: Any Agent Plugins–compatible client
- Installation: Point your client's plugin install command at this repository:
- Installation: https://github.com/GoogleCloudPlatform/data-agent-kit-plugin

## Limitations and caveats

- Security: Your agent can run tools and commands on your behalf. Apply the **principle of
- Security: least privilege** to every CLI, MCP server, and resource it can access:
- Security: service account impersonation
- Security: instead of end-user credentials.
- Security: - Grant the service account only the
- Security: Principal Access Boundary policies
- Security: with a condition in the policy binding to restrict your agent's service
- Security: accounts to intended projects.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/data-agent-kit-plugin/blob/main/README.md
- README SHA: 1e1cc45421c397a27105f102162a979c673974f5
- Manifests: mcp/package.json, skills/dak-setup/scripts/package.json
- Sampled source files: mcp/server.ts, skills/gcp-managed-airflow-recommendations/scripts/lib/__init__.py, skills/gcp-managed-airflow-recommendations/scripts/lib/flagutils.py, skills/gcp-managed-airflow-recommendations/scripts/lib/monitoring.py
- Git tree state: captured
- Evidence fingerprint: 6ad81b821ce78dd266c77d0d6e9be4bcfb042987cf1dc4881979943c24be8f91

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
