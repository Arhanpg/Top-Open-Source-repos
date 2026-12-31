# microsoft/Build26-DEM333-how-foundry-integrates-with-open-source-frameworks-and-tools

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-DEM333-how-foundry-integrates-with-open-source-frameworks-and-tools
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:50:09+00:00

## Project purpose

This demo walks through building a practical OpenClaw like agent using open-source technologies and then operationalizing the same solution in Microsoft Foundry. You will see how to connect enterprise tools with the Model Context Protocol, codify repeatable behavior with skills, add browser automation with Playwright CLI, observe with OpenTelemetry, and move from local development to cloud-hosted agents using open protocols like Responses API and A2A agent-to-agent communication.

## Why this project is used

Demo building a practical agent using open-source tools then operationalizing in Microsoft Foundry — MCP, Playwright, OpenTelemetry, Responses API, and A2A agent communication. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: a2a-sdk, deepagents, httpx, langchain, langchain-azure-ai, langchain-mcp-adapters, langchain-openai, mcp, msal, opentelemetry-sdk, rich
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/a2a-directory/a2a-directory/__main__.py, src/a2a-directory/a2a-directory/server.py, src/myclaw/main.py, src/myclaw/server.py

## Setup and usage

- 🚀 Getting started: If you're following this demo at your own pace:
- 🚀 Getting started: - Clone this repository
- 🚀 Getting started: - Follow the setup instructions in docs/PREREQ.md
- 🚀 Getting started: - Configure environment variables in .env file.
- 🚀 Getting started: - Run the local agent with cd src && uv run python main.py --agent demo
- 🚀 Getting started: - Deploy the same agent as a Foundry hosted agent with docs/HOSTED_AGENT_DEPLOYMENT.md
- 🚀 Getting started: - Invoke hosted agents from Copilot CLI through the generic A2A directory bridge in docs/HOSTED_AGENT_DEPLOYMENT.md
- 🚀 Getting started: - Review the walkthrough in docs/SCRIPT.md

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-DEM333-how-foundry-integrates-with-open-source-frameworks-and-tools/blob/main/README.md
- README SHA: 8d3d01b1ce468fa80d9fb5532b16bad0976856e4
- Manifests: src/a2a-directory/pyproject.toml, src/myclaw/Dockerfile, src/myclaw/pyproject.toml
- Sampled source files: src/a2a-directory/a2a-directory/__main__.py, src/a2a-directory/a2a-directory/server.py, src/myclaw/main.py, src/myclaw/server.py
- Git tree state: captured
- Evidence fingerprint: f52c6da7cca21c39465dab59dd193d51d8007e5255861e514c2471cbed7de3ff

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
