# awslabs/agentic-developer-platform

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/agentic-developer-platform
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:06:23+00:00

## Project purpose

Connect Claude Code, Codex, or Kimi Code through one ADP gateway. Developers sign in with GitHub using short-lived, automatically refreshed credentials. As teams grow, organizations can enforce budgets and rate limits at every level.

## Why this project is used

Connect Claude Code, Codex, or Kimi Code through one ADP gateway. Developers sign in with GitHub using short-lived, automatically refreshed credentials. As teams grow, organizations can enforce budgets and rate limits at every level.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, HCL, Shell, Go, JavaScript, Dockerfile, CSS, PLpgSQL, HTML, PowerShell, Go Template, Ruby, Java, Makefile, C, Mako, Smarty, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: PyJWT, alembic, anyio, asgi-lifespan, asyncpg, boto3, certifi, cryptography, email-validator, fastapi, httpcore, httpx, moto, passlib, prometheus-client, pyarrow, pydantic, pydantic-settings, pytest, pytest-asyncio, python-json-logger, python-multipart, pyyaml, redis, regex, respx, rfc8785, sqlalchemy, urllib3, uvicorn, websockets
- Build/package tools: Docker build configuration, npm-compatible manifest, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modules/agent-factory/agent/src/index.ts, modules/agent-factory/agent/src/invocability-probe/index.ts, modules/agent-factory/agent/src/types/index.ts, modules/agent-factory/agent/src/utils/spill/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Built as a SaaS platform: - **Serve many organizations from one installation.** Manage organizations, departments, teams, users, and memberships in one ADP deployment.
- Built as a SaaS platform: - **Keep tenants separate.** Tenant-aware identity, roles, and access checks scope each organization's users and activity.
- Built as a SaaS platform: - **Administer the platform centrally.** Onboard users, manage organization connections, and view agent activity in the admin interface.
- Built as a SaaS platform: - **Isolate Bedrock costs by AWS account.** Teams can bring their own AWS accounts. Map a team to a verified account so its model requests are billed there and use that account's Bedrock quotas.

## Evidence and provenance

- README: https://github.com/awslabs/agentic-developer-platform/blob/main/README.md
- README SHA: b8da6a71eeb9267b1f5f9aa7e3dbf3dc434a0efc
- Manifests: demos/domain-mri/package.json, modules/agent-context/pyproject.toml, modules/agent-factory/Makefile, modules/agent-factory/pyproject.toml, modules/gateway/Dockerfile, modules/gateway/pyproject.toml
- Sampled source files: modules/agent-factory/agent/src/index.ts, modules/agent-factory/agent/src/invocability-probe/index.ts, modules/agent-factory/agent/src/types/index.ts, modules/agent-factory/agent/src/utils/spill/index.ts
- Git tree state: captured
- Evidence fingerprint: a56380ccbb2260068c489085fd3dc62d64bd612b25965832fe4cad24dedd1bbc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
