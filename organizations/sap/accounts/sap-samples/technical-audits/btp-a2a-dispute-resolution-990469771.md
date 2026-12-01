# SAP-samples/btp-a2a-dispute-resolution

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/btp-a2a-dispute-resolution
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:54:24+00:00

## Project purpose

> [!NOTE] > **Experimental**: The current source code and architecture are experimental, intended for research and proof-of-concept purposes, and are subject to change.

## Why this project is used

This repository demonstrates an end-to-end scenario where multiple organizations collaborate through domain-specific agents (discovered via ORD and communicating via A2A) to resolve a customer dispute.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, CAP CDS, Dockerfile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @a2a-js/sdk, @cap-js/cds-typer, @cap-js/cds-types, @cap-js/ord, @sap/cds, @sap/cds-dk, @types/node, a2a-sdk, axios, bcrypt, click, cors, express, fastapi, google_adk, httpx, langchain, langchain-core, langchain-openai, langgraph, prettier, pydantic, python-dotenv, tsx, typescript, uvicorn, zod, zod-to-json-schema
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agents/azure-ai-foundry-a2a/main.py, agents/gcp-adk-a2a/main.py, agents/sap-agent-builder-a2a/agent-builder-a2a-agent-connector/srv/server.ts, agent-catalog/srv/a2a-router.ts

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/btp-a2a-dispute-resolution/blob/main/README.md
- README SHA: 10d0e2a8a6b92a41f764b7cb81e1210c4155d29b
- Manifests: agent-catalog/package.json, agents/azure-ai-foundry-a2a/requirements.txt, agents/gcp-adk-a2a/Dockerfile, agents/gcp-adk-a2a/requirements.txt, agents/sap-agent-builder-a2a/agent-builder-a2a-agent-connector/package.json
- Sampled source files: agents/azure-ai-foundry-a2a/main.py, agents/gcp-adk-a2a/main.py, agents/sap-agent-builder-a2a/agent-builder-a2a-agent-connector/srv/server.ts, agent-catalog/srv/a2a-router.ts
- Git tree state: captured
- Evidence fingerprint: 33ba9e9c1e95850bd9f90d5cdf525cbc57dc0e739ba3a91061e5a15dfec925fd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
