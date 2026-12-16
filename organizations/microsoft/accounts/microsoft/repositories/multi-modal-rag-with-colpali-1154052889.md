# microsoft/multi-modal-rag-with-colpali

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/multi-modal-rag-with-colpali](https://github.com/microsoft/multi-modal-rag-with-colpali)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/multi-modal-rag-with-colpali/blob/main/README.md)
- README blob SHA: b3674c11962966d6e98fa072e62b76be344d3fb7
- README bytes captured: 13658
- README truncated at capture limit: False
- Repository ID: 1154052889
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository provides a multi-modal RAG (Retrieval-Augmented Generation) solution that processes documents visually using late interaction embedding techniques. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T21:00:10+00:00

### Short excerpt (up to 300 words)

> ColPali is a multi-modal Follow the **first-run guide**

### README headings

- Multi-Modal RAG with ColPali on Azure Kubernetes Service (AKS)
- Vision Language Models & ColPali
- What is ColPali?
- What's Included
- Architecture Overview
- Event-Driven Document Processing
- Query & Retrieval
- Why Qdrant Vector Database + Azure Kubernetes Service?
- Why Qdrant Vector Database over AI Search for ColPali specific scenarios?
- Why AKS?
- Project Structure
- Scalability Optimizations
- Quick Start
- Container runtimes
- Contributing
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is ColPali?

> ColPali is a multi-modal

### Getting started and usage: Quick Start

> Follow the **first-run guide**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 448,176 |
| Bicep | 47,195 |
| PowerShell | 13,473 |
| Dockerfile | 6,172 |
| Go Template | 1,528 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- modules/agent/Dockerfile (capture: captured)
- modules/agent/pyproject.toml (capture: captured) — dependency clues: agent-framework-core, aiohttp, azure-identity, azure-monitor-opentelemetry, azure-storage-blob, chainlit, fastapi, httpx, pillow, pydantic, python-dotenv, qdrant-client, requests, sse-starlette, tenacity, uvicorn
- modules/colpali_inference/Dockerfile (capture: captured)
- modules/colpali_inference/pyproject.toml (capture: captured) — dependency clues: aiofiles, aiohttp, azure-monitor-opentelemetry, colpali-engine, fastapi, huggingface-hub, numpy, opentelemetry-instrumentation-fastapi, opentelemetry-instrumentation-logging, pillow, pydantic, python-dotenv, python-multipart, torch, transformers, uvicorn
- modules/document_processor/Dockerfile (capture: captured)
- modules/document_processor/pyproject.toml (capture: captured) — dependency clues: Pillow, aiohttp, azure-identity, azure-monitor-opentelemetry, azure-search-documents, azure-servicebus, azure-storage-blob, numpy, pydantic, pymupdf, pymupdf4llm, python-dotenv, qdrant-client, requests, tenacity

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 27
- Forks at capture: 10
- Last updated: 2026-10-29T14:49:25Z
- Last pushed: 2026-12-07T11:42:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/multi-modal-rag-with-colpali)
- [README](https://github.com/microsoft/multi-modal-rag-with-colpali/blob/main/README.md)
- [Issues](https://github.com/microsoft/multi-modal-rag-with-colpali/issues)
- [Releases](https://github.com/microsoft/multi-modal-rag-with-colpali/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
