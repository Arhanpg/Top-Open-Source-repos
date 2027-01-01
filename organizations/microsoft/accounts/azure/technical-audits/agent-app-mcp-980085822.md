# Azure/agent-app-mcp

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/agent-app-mcp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:29:04+00:00

## Project purpose

MCP tool server for Agent Landing Zone, using the official Python MCP SDK and Azure Container Apps. MCP_TOOLSETS is a startup-scoped JSON array in App Configuration (agent-lz). Missing or [] starts an authenticated, healthy server with no business tools. Select ["nl2sql"] explicitly for the supplied SQL tools and their application-owned Cosmos DB metadata/model/SQL dependencies. Invalid or unsupported selections fail startup. New reviewed toolsets use an explicit lazy factory in src/toolsets.py; no plugins are discovered automatically.

## Why this project is used

gpt-rag-mcp

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, PowerShell, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, aiohttp, azure-appconfiguration, azure-cosmos, azure-identity, azure-keyvault-secrets, mcp, openai, pyodbc, sqlglot, sqlparse, uvicorn
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/server.py, src/shared/__init__.py, src/shared/auth.py, src/shared/config.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/agent-app-mcp/blob/main/README.md
- README SHA: 272fb44c993ea8ef15e4fea85a4d572c9abd1189
- Manifests: Dockerfile, pyproject.toml, .github/scripts/requirements.txt
- Sampled source files: src/server.py, src/shared/__init__.py, src/shared/auth.py, src/shared/config.py
- Git tree state: captured
- Evidence fingerprint: 56287865406497ba0d73c97d727834ee130d6b52605589c69bb326df6eaf4016

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
