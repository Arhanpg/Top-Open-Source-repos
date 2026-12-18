# NVIDIA/NeMo-Retriever

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/NeMo-Retriever
- Default branch inspected: main
- Repository ID: 846145923
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Confidence: high for selected service-auth and dependency declarations; full service authorization matrix not exhaustively reviewed.
- Manual review date: 2026-12-18

## Project purpose

NeMo Retriever is a document extraction and ingestion framework that extracts text, tables, charts and images, normalizes results into structured outputs, computes embeddings and supports downstream RAG systems.

## Core features

- Document/page splitting and classification of text, tables, charts and infographics.
- OCR and semantic extraction into structured JSON.
- Embedding computation and vector-store integration, including LanceDB.
- Integrations with NVIDIA NIMs and multiple open models.
- CLI/library and service deployment paths; production guidance uses Kubernetes and Helm.
- README identifies the 26.08 branch as the latest supported release at review; main is active development and may be ahead of that release.

## Technology and architecture

- Python 3.12 package metadata in the inspected project; Linux x86_64/aarch64 dependency resolution is explicitly handled, with more limited base-install support on Windows/macOS.
- Uses document parsing, OCR, vector indexing, Ray, FastAPI, NIM clients and related model-serving dependencies.
- Reviewed service authentication includes bearer token handling, internal shared-token headers and gateway-to-worker handoff metadata.
- The authorized scope is read from middleware-populated request state rather than a raw caller-supplied header.
- Remote NVIDIA API credentials can be resolved from explicit input or environment variables and selected runtime environment values are collected for Ray workers.

## Security and deployment caveats

- Treat PDFs, office documents, images, HTML and remote URLs as untrusted parser input. Bound file sizes, redirects, network access, parser CPU/memory, concurrency and extraction output.
- Protect internal service tokens and ensure the gateway is the only trusted component allowed to set authorized-scope and handoff headers.
- The remote API key forwarding helper passes NVIDIA_API_KEY into the worker environment; secure Ray worker identity, environment access, logs and process inspection, and scope API keys minimally.
- Align deployments with a supported release branch and its corresponding Helm/chart versions; main may be ahead of GA documentation.
- No confirmed vulnerability was established by the selected static review.

## Evidence

- [README](https://github.com/NVIDIA/NeMo-Retriever/blob/main/README.md)
- [SECURITY.md](https://github.com/NVIDIA/NeMo-Retriever/blob/main/SECURITY.md)
- [Python project manifest](https://github.com/NVIDIA/NeMo-Retriever/blob/main/nemo_retriever/pyproject.toml)
- [Service authentication and scope authorization](https://github.com/NVIDIA/NeMo-Retriever/blob/main/nemo_retriever/src/nemo_retriever/service/auth.py)
- [Remote API key handling](https://github.com/NVIDIA/NeMo-Retriever/blob/main/nemo_retriever/src/nemo_retriever/common/remote_auth.py)
- [Remote authentication tests](https://github.com/NVIDIA/NeMo-Retriever/blob/main/nemo_retriever/tests/test_remote_auth.py)

## Review boundary

Manual static review of README, security policy, project manifest, service auth, remote credential handling and associated tests. No service build, Helm/Kubernetes deployment, NIM call, Ray cluster, OCR workload, file upload, API request, tenant isolation test or security assessment was performed.
