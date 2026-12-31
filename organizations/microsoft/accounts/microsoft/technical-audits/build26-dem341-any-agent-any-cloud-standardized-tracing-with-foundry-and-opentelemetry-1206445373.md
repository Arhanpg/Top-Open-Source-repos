# microsoft/Build26-DEM341-any-agent-any-cloud-standardized-tracing-with-foundry-and-opentelemetry

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-DEM341-any-agent-any-cloud-standardized-tracing-with-foundry-and-opentelemetry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:52:46+00:00

## Project purpose

Teams are shipping agents across clouds and frameworks, but telemetry is fragmented. In this demo, see how Microsoft Foundry and OpenTelemetry GenAI semantic conventions bring consistent observability to agents built with different frameworks and hosted on different clouds. We will walk through a multi-agent travel concierge, diagnose routing and latency with unified traces, and close the loop with trace-based evaluation in Microsoft Foundry.

## Why this project is used

Demo walkthrough and sample code for standardized multi-agent observability across clouds using Azure AI Foundry and OpenTelemetry GenAI semantic conventions. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Bicep, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: a2a-sdk, azure-ai-agentserver-responses, azure-ai-projects, azure-identity, boto3, deepagents, fastapi, google-adk, google-cloud-aiplatform, langchain, langchain-azure-ai, langchain-core, langgraph, microsoft-opentelemetry, openai, opentelemetry-instrumentation-httpx, opentelemetry-sdk, pydantic, uvicorn
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/agents/bengaluru-adk/main.py, src/agents/seattle-langgraph/main.py, src/agents/xian-a2a/main.py, src/orchestrator-deepagents/main.py

## Setup and usage

- Getting started: If you are following the demo at your own pace:
- Getting started: 1. Clone this repository.
- Getting started: 2. Review the session map below to find the docs, samples, slides, and community links.
- Getting started: 3. Open the demo walkthrough and sample code when they are published in this repo.
- Getting started: 4. Use GitHub Issues for questions, bugs, or follow-up requests.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-DEM341-any-agent-any-cloud-standardized-tracing-with-foundry-and-opentelemetry/blob/main/README.md
- README SHA: 69d9daf8c833c9b1aa76deac497b171a2a19870e
- Manifests: src/orchestrator-deepagents/Dockerfile, src/orchestrator-deepagents/requirements.txt, src/agents/bengaluru-adk/Dockerfile, src/agents/bengaluru-adk/requirements.txt, src/agents/seattle-langgraph/Dockerfile, src/agents/seattle-langgraph/requirements.txt
- Sampled source files: src/agents/bengaluru-adk/main.py, src/agents/seattle-langgraph/main.py, src/agents/xian-a2a/main.py, src/orchestrator-deepagents/main.py
- Git tree state: captured
- Evidence fingerprint: e541d12de62eb3016800a0d8f0a0872430bc0586d26ac16839fd9c19edd8474f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
