# GoogleCloudPlatform/conversational-insights-devkit

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/conversational-insights-devkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:39:32+00:00

## Project purpose

The **Conversational Insights DevKit (cxidk)** is an AI-native Python library, Model Context Protocol (**MCP**) server, and **Google Agent Development Kit (ADK)** integration for Google Cloud Conversational Insights (formerly **Contact Center AI / CCAI Insights**, part of **Customer Engagement Suite**).

## Why this project is used

A high level scripting API for Conversational Insights

## Core features

- **Read & Analytics APIs**: Token-budgeted conversation listing (BASIC view by: **Read & Analytics APIs**: Token-budgeted conversation listing (BASIC view by
  - Evidence: README.md#Key Features
- **Guarded Configuration Promotion (ConfigOps)**: Atomic GCS bundle export,: **Guarded Configuration Promotion (ConfigOps)**: Atomic GCS bundle export,
  - Evidence: README.md#Key Features
- **Vendor Transcript Onboarding**: Deterministic JSON Schema validation and: **Vendor Transcript Onboarding**: Deterministic JSON Schema validation and
  - Evidence: README.md#Key Features
- **MCP Server (cxidk-mcp)**: Ready for Gemini CLI, Claude Code, Cursor, VS Code: **MCP Server (cxidk-mcp)**: Ready for Gemini CLI, Claude Code, Cursor, VS Code
  - Evidence: README.md#Key Features
- **Google ADK Integration (cxidk.ai.adk)**: First-class FunctionTool (require_confirmation: **Google ADK Integration (cxidk.ai.adk)**: First-class FunctionTool (require_confirmation
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, JavaScript, HTML, CSS, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Flask, Flask-Cors, Werkzeug, cloudevents, cxidk, functions-framework, google-api-core, google-auth, google-cloud-contact-center-insights, google-cloud-storage, google-genai, grpcio, grpcio-status, gunicorn, jsonschema, pydantic, pyjwt, python-dotenv, requests
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cxidk/ai/mcp/__main__.py, src/cxidk/ai/mcp/server.py, src/cxidk/workflow/demo_artifacts/runners/agentic_chat/main.py, src/cxidk/workflow/demo_artifacts/runners/agentic_cxas_chat/main.py

## Setup and usage

- Requirements & Installation: Requires **Python 3.11+**.
- Requirements & Installation: python3 -m venv .venv
- Requirements & Installation: source .venv/bin/activate
- Quickstart 1: Python SDK (CxContext & Read APIs): from cxidk import CxContext
- Quickstart 1: Python SDK (CxContext & Read APIs): from cxidk.ai.tools import insights_calculate_stats, insights_list_conversations
- Quickstart 1: Python SDK (CxContext & Read APIs): cx = CxContext(project_id="my-gcp-project", location="us-central1")
- Quickstart 1: Python SDK (CxContext & Read APIs): stats = insights_calculate_stats(filter='medium="PHONE_CALL"', cx=cx)
- Quickstart 1: Python SDK (CxContext & Read APIs): page = insights_list_conversations(page_size=10, cx=cx)

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/conversational-insights-devkit/blob/main/README.md
- README SHA: 57382f1b2834dda80a1cea767856d4789136cbf7
- Manifests: pyproject.toml, requirements.txt, deploy/mcp-cloud-run/Dockerfile, examples/terraform/cloud_run_function_ingest/function/requirements.txt, src/cxidk/workflow/demo_artifacts/ui/Dockerfile, src/cxidk/workflow/demo_artifacts/ui/requirements.txt
- Sampled source files: src/cxidk/ai/mcp/__main__.py, src/cxidk/ai/mcp/server.py, src/cxidk/workflow/demo_artifacts/runners/agentic_chat/main.py, src/cxidk/workflow/demo_artifacts/runners/agentic_cxas_chat/main.py
- Git tree state: captured
- Evidence fingerprint: dcbf26388264a79e1d3974c925b3aed30eabbe668cdf9b321cb31ce27c2fbce5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
