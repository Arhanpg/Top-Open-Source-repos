# Azure/ado-summary-agent

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ado-summary-agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:17:47+00:00

## Project purpose

An intelligent Azure DevOps work item analysis system that generates deterministic, fact-based executive summaries using AI with comprehensive 3-month history integration.

## Why this project is used

An intelligent Azure DevOps work item analysis system that generates deterministic, fact-based executive summaries using AI with comprehensive 3-month history integration.

## Core features

- **Air-Gapped AI**: Work item descriptions, comments, and sensitive project data processed entirely offline: **Air-Gapped AI**: Work item descriptions, comments, and sensitive project data processed entirely offline
  - Evidence: README.md#Data Protection Features
- **Credential Security**: PAT tokens stored in environment variables, never hardcoded: **Credential Security**: PAT tokens stored in environment variables, never hardcoded
  - Evidence: README.md#Data Protection Features
- **Local File Output**: Summaries saved to local files, no cloud storage required: **Local File Output**: Summaries saved to local files, no cloud storage required
  - Evidence: README.md#Data Protection Features
- **Minimal Attack Surface**: Command-line tool with no network listeners or exposed services: **Minimal Attack Surface**: Command-line tool with no network listeners or exposed services
  - Evidence: README.md#Data Protection Features
- **Microsoft Compliance**: Uses only Microsoft-approved Azure DevOps APIs: **Microsoft Compliance**: Uses only Microsoft-approved Azure DevOps APIs
  - Evidence: README.md#Data Protection Features
- **Deterministic Output**: 0% hallucination rate with strict prompting: **Deterministic Output**: 0% hallucination rate with strict prompting
  - Evidence: README.md#✅ Capabilities
- **Rich Context**: 120k character window with 3-month history: **Rich Context**: 120k character window with 3-month history
  - Evidence: README.md#✅ Capabilities
- **Comprehensive Analysis**: Work items, relationships, team activity: **Comprehensive Analysis**: Work items, relationships, team activity
  - Evidence: README.md#✅ Capabilities
- **Professional Format**: Clean markdown with structured insights: **Professional Format**: Clean markdown with structured insights
  - Evidence: README.md#✅ Capabilities
- **Reliable Processing**: 100% AI-generated summaries with retry logic: **Reliable Processing**: 100% AI-generated summaries with retry logic
  - Evidence: README.md#✅ Capabilities

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-devops, ollama, pytest, python-dotenv, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.py, src/__init__.py, src/ado_client.py, src/agent.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Enterprise-Grade Security Design: - **Zero Cloud AI Exposure**: All AI processing runs locally using Ollama + Phi-3.5 model
- Enterprise-Grade Security Design: - **No Internet Ports**: No web servers or external API endpoints that could expose data
- Enterprise-Grade Security Design: - **Local CPU Processing**: Sensitive work item data never leaves your machine
- Enterprise-Grade Security Design: - **Direct ADO Integration**: Uses standard Azure DevOps REST API with your existing credentials
- Enterprise-Grade Security Design: - **No Third-Party AI Services**: Eliminates data sharing with OpenAI, Azure OpenAI, or other cloud providers
- ⚠️ Limitations: - **Model Dependency**: Requires Ollama with Phi-3.5 model
- ⚠️ Limitations: - **Processing Time**: ~90 seconds per work item (with full context)
- ⚠️ Limitations: - **Azure DevOps Only**: Designed specifically for ADO work items

## Evidence and provenance

- README: https://github.com/Azure/ado-summary-agent/blob/main/README.md
- README SHA: ec27ea9c5655676c2e9d6ae3596697b4e2118e31
- Manifests: requirements.txt
- Sampled source files: src/main.py, src/ado_client.py, src/agent.py
- Git tree state: captured
- Evidence fingerprint: c33675db89d150172ac94979f9ae75cf92cc41407bdacfd0c08c9850f745b679

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
