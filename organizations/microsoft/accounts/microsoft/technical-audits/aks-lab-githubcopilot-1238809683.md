# microsoft/AKS-Lab-GitHubCopilot

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AKS-Lab-GitHubCopilot
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:11:07+00:00

## Project purpose

> A hands-on lab series that teaches you to deliver a multi-agent retail supply-chain solution **end-to-end through a team of six GitHub Copilot Custom Coding Agents** — from requirements through deployment. > Stack: **Microsoft Agent Framework (MAF)** + **GitHub Copilot SDK** (gpt-5.5) + **AKS** + **Azure Container Apps** + **Microsoft Entra ID** + **Microsoft Defender for Cloud**.

## Why this project is used

ZavaShop multi-agent retail demo on AKS + ACA. Specs, MCP servers, agents, tests, Bicep/Helm and CI are all authored by 6 GitHub Copilot Custom Coding Agents using Microsoft Agent Framework + Copilot SDK.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile, Shell, Bicep, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: agent-framework-core, agent-framework-github-copilot, fastapi, httpx, mcp, opentelemetry-api, opentelemetry-sdk, pydantic, pydantic-settings, structlog, uvicorn
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agents/inventory/server.py, src/agents/logistics/server.py, src/agents/orchestrator/server.py, src/agents/pricing/server.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform foundations (Lab 01): - AKS landing zone accelerator
- Platform foundations (Lab 01): - AKS architecture guidance
- Platform foundations (Lab 01): - Azure Kubernetes Service (AKS) overview
- Platform foundations (Lab 01): - Azure Container Apps overview
- Platform foundations (Lab 01): - Azure Container Registry introduction
- Platform foundations (Lab 01): - Azure Key Vault overview
- Platform foundations (Lab 01): - Managed identities for Azure resources
- Platform foundations (Lab 01): - Microsoft Defender for Cloud

## Evidence and provenance

- README: https://github.com/microsoft/AKS-Lab-GitHubCopilot/blob/main/README.md
- README SHA: 2fdfa2b9577e14e0e1ebf65eb9ff2ea6f5b4d881
- Manifests: pyproject.toml, src/agents/inventory/Dockerfile, src/agents/logistics/Dockerfile, src/agents/orchestrator/Dockerfile, src/agents/pricing/Dockerfile, src/agents/supplier/Dockerfile
- Sampled source files: src/agents/inventory/server.py, src/agents/logistics/server.py, src/agents/orchestrator/server.py, src/agents/pricing/server.py
- Git tree state: captured
- Evidence fingerprint: 262c4d810ab4e8479f705f947b62a92eb01c580c0dcca1474f62bb66a85f3634

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
