# microsoft/Build-your-own-copilot-Solution-Accelerator

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build-your-own-copilot-Solution-Accelerator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:42:24+00:00

## Project purpose

This solution accelerator is a powerful tool that helps you create your own copilots. The accelerator can be used by any customer looking for reusable architecture and code snippets to build custom copilots with their own enterprise data.

## Why this project is used

Solution Accelerator to show how to build your own copilot

## Core features

- **Data processing**: **Data processing**
  - Evidence: README.md#Key features
- **Semantic search**: **Semantic search**
  - Evidence: README.md#Key features
- **Summarization**: **Summarization**
  - Evidence: README.md#Key features
- **Chat with data**: **Chat with data**
  - Evidence: README.md#Key features

## Technology stack

- Languages: TypeScript, Python, Bicep, Shell, CSS, Jupyter Notebook, PowerShell, Dockerfile, JavaScript, HTML, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: aiohttp, ansible-core, autoflake, azure-ai-inference, azure-ai-projects, azure-ai-textanalytics, azure-cosmos, azure-identity, azure-keyvault-secrets, azure-monitor-events-extension, azure-monitor-opentelemetry, azure-search-documents, azure-storage-blob, azure-storage-file-datalake, beautifulsoup4, black, datetime, flake8, httpx, isort, msal, openai, opentelemetry-api, opentelemetry-exporter-otlp-proto-grpc, opentelemetry-exporter-otlp-proto-http, opentelemetry-instrumentation, opentelemetry-sdk, opentelemetry-semantic-conventions, packaging, pandas, py, pymssql, pyodbc, pypdf, pytest, pytest-asyncio, pytest-check, pytest-cov, pytest-html, pytest-playwright, pytest-reporter-html1, python-dotenv, quart, quart-session, semantic_kernel, uvicorn
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/App/app.py, src/App/frontend/src/api/index.ts, src/App/frontend/src/components/Answer/index.ts, src/App/frontend/src/components/QuestionInput/index.ts

## Setup and usage

No setup information established.

## Limitations and caveats

- Security guidelines: This template uses Azure Key Vault to store all connections to communicate between resources.
- Security guidelines: This template also uses Managed Identity for local development and deployment.
- Security guidelines: To ensure continued best practices in your own repository, we recommend that anyone creating solutions based on our templates ensure that the Github secret scanning setting is enabled.
- Security guidelines: You may want to consider additional security measures, such as:
- Security guidelines: * Enabling Microsoft Defender for Cloud to secure your Azure resources.
- Security guidelines: * Protecting the Azure Container Apps instance with a firewall and/or Virtual Network.

## Evidence and provenance

- README: https://github.com/microsoft/Build-your-own-copilot-Solution-Accelerator/blob/main/README.md
- README SHA: 3707457efdf93b8d44270a810bef9d43c4d45f87
- Manifests: .devcontainer/Dockerfile, infra/vscode_web/requirements.txt, src/App/requirements.txt, tests/e2e-test/requirements.txt, infra/scripts/fabric_scripts/requirements.txt, infra/scripts/index_scripts/requirements.txt
- Sampled source files: src/App/app.py, src/App/frontend/src/api/index.ts, src/App/frontend/src/components/Answer/index.ts, src/App/frontend/src/components/QuestionInput/index.ts
- Git tree state: captured
- Evidence fingerprint: 16a872d3218780afaf8458473689878627498a15297f69b04c91cb5ec3a5502e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
