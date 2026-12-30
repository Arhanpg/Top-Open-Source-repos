# microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:07:27+00:00

## Project purpose

Taking an AI agent from a working prototype to a reliable, scalable production service involves real engineering: deployment, tools, memory, long-running work, human oversight, and observability. This breakout walks that journey using two sample agents you can run yourself on **Microsoft Foundry**:

## Why this project is used

Engineering patterns for taking AI agents to production — deployment, tools, memory, long-running work, human oversight, and observability at scale. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Bicep, PowerShell, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: agent-framework-core, agent-framework-durabletask, agent-framework-foundry, agent-framework-openai, aiohttp, azure-ai-agentserver-core, azure-ai-agentserver-responses, azure-identity, azure-storage-blob, debugpy, durabletask, durabletask-azuremanaged, httpx, mcp, python-dotenv, requests
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/fibey-coordinator/main.py, src/field-ops-agent/main.py, src/fibey-coordinator/durable_orchestration.py, src/fibey-coordinator/durable_startup.py

## Setup and usage

- 🚀 Getting started: You can deploy both agents to your own Microsoft Foundry project with the Azure
- 🚀 Getting started: - An Azure subscription with access to Microsoft Foundry
- 🚀 Getting started: - Azure Developer CLI (azd) v1.24+
- 🚀 Getting started: - The Foundry agents extension: azd extension install azure.ai.agents
- 🚀 Getting started: **Required permissions**
- 🚀 Getting started: azd provision creates the Foundry project, model deployment, ACR, storage, and
- 🚀 Getting started: App Insights — and assigns Azure RBAC role assignments to the agent and project
- 🚀 Getting started: identities. To run the full deploy you need:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-BRK241-from-prototype-to-production-build-and-run-agents-at-scale/blob/main/README.md
- README SHA: ad8caef59b88a323e55fd2d77a606fce4c40497a
- Manifests: src/fibey-coordinator/Dockerfile, src/fibey-coordinator/requirements.txt, src/field-ops-agent/Dockerfile, src/field-ops-agent/requirements.txt
- Sampled source files: src/fibey-coordinator/main.py, src/field-ops-agent/main.py, src/fibey-coordinator/durable_orchestration.py, src/fibey-coordinator/durable_startup.py
- Git tree state: captured
- Evidence fingerprint: 9b7dab95dadde776a6e197842e5de1ddca179630887a2b86651e79ee45e54642

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
