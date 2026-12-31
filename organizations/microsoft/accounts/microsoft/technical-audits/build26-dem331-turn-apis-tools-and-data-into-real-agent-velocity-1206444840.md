# microsoft/Build26-DEM331-turn-apis-tools-and-data-into-real-agent-velocity

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-DEM331-turn-apis-tools-and-data-into-real-agent-velocity
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:47:29+00:00

## Project purpose

Building high-quality agentic applications requires well-structured data — but real-world data is often multi-modal, unorganized, and error-prone. In this demo, a **Fiber Cut Response Agent** triages a critical network incident end-to-end: complex field documents (PDFs with tables, photos, engineering diagrams, splice sheets, and audio transcripts) are processed by **Azure Content Understanding** using prebuilt and custom analyzers, then reasoned over by an LLM (Foundry model) to produce a root cause diagnosis, materials plan, and crew dispatch email. The demo also shows how the **Microsoft Agent Framework** wraps Content Understanding into a reusable context provider for multi-turn agent conversations with automatic analysis and caching.

## Why this project is used

Demo of a Fiber Cut Response Agent using Azure Content Understanding to process multi-modal field documents (PDFs, photos, diagrams, audio) and reason with Foundry models for incident triage. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, HTML, Python, CSS, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: agent-framework-azure-contentunderstanding, agent-framework-foundry, azure-ai-contentunderstanding, azure-identity, dash, dash-iconify, dash-mantine-components, openai, pillow, pymupdf, python-dotenv
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demo-app/app.py, demo-app/assets/keyboard.js, demo-app/components/__init__.py, demo-app/components/code_panel.py

## Setup and usage

- 🚀 Getting started: If you're following these steps at your own pace:
- 🚀 Getting started: **Option A — Run the source notebook** (recommended for learning)
- 🚀 Getting started: 1. Clone this repository
- 🚀 Getting started: 2. Install Python dependencies:
- 🚀 Getting started: pip install azure-ai-contentunderstanding --pre pymupdf python-dotenv openai agent-framework-azure-contentunderstanding agent-framework-foundry --pre
- 🚀 Getting started: 3. Create a .env file in the src/ folder with your Azure Content Understanding endpoint and key:
- 🚀 Getting started: CONTENTUNDERSTANDING_ENDPOINT=https:// .services.ai.azure.com/
- 🚀 Getting started: CONTENTUNDERSTANDING_KEY= # or omit to use DefaultAzureCredential

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-DEM331-turn-apis-tools-and-data-into-real-agent-velocity/blob/main/README.md
- README SHA: 5a7a941dcde9e9a7983dc2c6f35d2968614e682f
- Manifests: demo-app/pyproject.toml
- Sampled source files: demo-app/app.py, demo-app/assets/keyboard.js, demo-app/components/__init__.py, demo-app/components/code_panel.py
- Git tree state: captured
- Evidence fingerprint: 1744c98a212c2ab094b51906a197d7035f76c4ce63d75f391f5458099e85b80e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
