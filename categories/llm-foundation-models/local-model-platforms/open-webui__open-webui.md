---
repository: open-webui/open-webui
url: https://github.com/open-webui/open-webui
category: llm-foundation-models
subcategory: local-model-platforms
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, package.json, backend requirements, LICENSE, LICENSE_NOTICE and LICENSE_HISTORY inspected
---

# open-webui/open-webui

**GitHub:** [https://github.com/open-webui/open-webui](https://github.com/open-webui/open-webui)  
**Category:** LLM and foundation-model ecosystem / local model platforms  
**Default branch:** `main`  
**Audit status:** Manual static review of the application overview, frontend/backend manifests and license history. No deployment, model connection or user workflow was run.

## Technology stack

- **Backend:** Python 3.11–3.12 in the inspected package metadata; FastAPI, Uvicorn, Pydantic, SQLAlchemy, Alembic, Socket.IO, Redis and asynchronous database adapters.
- **Frontend:** Svelte 5, SvelteKit, Vite, TypeScript and Tailwind CSS, as declared in `package.json`.
- **Model/provider integrations:** Ollama, OpenAI-compatible APIs, Anthropic, Hugging Face Transformers, Sentence Transformers and MCP.
- **Knowledge / retrieval:** ChromaDB, Weaviate, OpenSearch and optional integrations for vector databases and search providers.
- **Document and media processing:** PDF/Office parsers, OCR, ONNX Runtime, Faster-Whisper, audio libraries, image/video helpers and document-intelligence integrations.
- **Deployment:** Python package, Docker variants (standard, slim, CUDA and Ollama), Compose/Kubernetes guidance and desktop ecosystem integrations.
- **License:** Custom Open WebUI License for newer contributions; earlier code remains under prior licenses as specified in `LICENSE_NOTICE` and `LICENSE_HISTORY`.

## Core features

- Self-hosted web application for interacting with local and hosted AI models.
- Connects to local models through Ollama and to cloud models through OpenAI-compatible/provider APIs.
- Offers user-facing chat, model/provider management and configurable extensions.
- Supports Agent Client Protocol (ACP) integrations and MCP-related capabilities.
- Includes knowledge-base / retrieval support, document ingestion, embeddings and multiple vector-store integrations.
- Provides offline-oriented deployment options; README also documents Docker tags that add CUDA acceleration or bundle Ollama.
- Ecosystem extensions connect the interface to terminals, tools, computer access and synchronized knowledge bases.

## Why and how it is useful

Open WebUI is useful as a self-hostable interface and integration layer for local or cloud LLMs. It can give users a consistent chat/knowledge interface while keeping the model runtime separate (for example, Ollama or an OpenAI-compatible server). It is more than a chat window: it includes document ingestion, retrieval, provider integrations and agent/tool extensions.

## Evidence and verification status

- [Upstream README](https://github.com/open-webui/open-webui/blob/main/README.md)
- [Python package metadata](https://github.com/open-webui/open-webui/blob/main/pyproject.toml)
- [Frontend package manifest](https://github.com/open-webui/open-webui/blob/main/package.json)
- [Backend requirements](https://github.com/open-webui/open-webui/blob/main/backend/requirements.txt)
- [Current LICENSE](https://github.com/open-webui/open-webui/blob/main/LICENSE)
- [License notice](https://github.com/open-webui/open-webui/blob/main/LICENSE_NOTICE)
- [License history](https://github.com/open-webui/open-webui/blob/main/LICENSE_HISTORY)
- Verified: backend Python range, frontend/backend technology stack, supported connection categories, deployment packaging and documented license boundaries.
- **Important licensing caveat:** The current Open WebUI License includes a branding-preservation condition. It prohibits removing, obscuring or replacing Open WebUI branding except for deployments/distributions with no more than 50 end users in a rolling 30-day period, with prior written permission, or under an enterprise license. The repo also states that earlier contributions retain their original licenses. Review the actual license and contribution history before redistributing or white-labelling.
- **Privacy / deployment caveat:** “Offline” depends on how the instance is configured. Connecting cloud providers or external embedding, document, search and agent services sends data to those services under their respective terms.
- Not verified: Docker deployment, local-model compatibility, user-data isolation, external-provider behavior, security posture, retrieval quality or production suitability.
