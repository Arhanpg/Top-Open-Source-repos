---
repository: chroma-core/chroma
url: https://github.com/chroma-core/chroma
category: rag-knowledge-systems
subcategory: vector-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, pyproject.toml, Cargo.toml and Apache-2.0 LICENSE inspected
---

# chroma-core/chroma

**GitHub:** [https://github.com/chroma-core/chroma](https://github.com/chroma-core/chroma)  
**Category:** RAG and knowledge systems / embedding and vector database  
**Default branch:** `main`  
**Audit status:** Manual static review of the Python/Rust codebase, API model, package metadata and license. No collection, embedding function or persistence workload was run.

## Technology stack

- **Python package:** `chromadb`, with dynamic version metadata and Python 3.9+.
- **Native implementation:** Rust workspace with a Python binding built using Maturin/PyO3.
- **Python dependencies:** Pydantic, NumPy, ONNX Runtime, tokenizers, Uvicorn, gRPC, OpenTelemetry, HTTPX and related API/runtime packages.
- **Rust components:** Indexing, storage, log, system, query, WAL, cache and API-related crates.
- **Interfaces:** Python and JavaScript clients; embedded/in-memory and client-server usage paths are shown in the README.
- **License:** Apache-2.0.

## Core features

- Provides a database abstraction for storing documents, metadata and embeddings in collections.
- Supports adding, updating, deleting and retrieving records by ID.
- Provides similarity search over query text or caller-supplied embeddings.
- README says Chroma can handle tokenization, embedding and indexing automatically, while also allowing custom embeddings.
- Supports metadata and document-content filters.
- Can be used in-memory for prototyping, with persistent storage or through a local server/client-server mode.
- Chroma Cloud is described separately as a hosted vector, hybrid and full-text search service.

## Why and how it is useful

Chroma is useful for building RAG prototypes and applications that need to store document chunks and retrieve semantically similar content. Its simple collection API and optional integrated embedding path reduce initial setup, while custom embeddings and client-server mode allow teams to adapt the retrieval layer as their system grows.

## Evidence and verification status

- [Upstream README](https://github.com/chroma-core/chroma/blob/main/README.md)
- [Python package metadata](https://github.com/chroma-core/chroma/blob/main/pyproject.toml)
- [Rust workspace](https://github.com/chroma-core/chroma/blob/main/Cargo.toml)
- [LICENSE](https://github.com/chroma-core/chroma/blob/main/LICENSE)
- [Official documentation](https://docs.trychroma.com/)
- Verified: Python floor, package/runtime dependencies, Rust workspace, Maturin/PyO3 build, collection API and Apache-2.0 license.
- **Deployment caveat:** In-memory local use, persistent single-node use, self-hosted server mode and Chroma Cloud are distinct deployment models. Select and secure the intended mode before relying on it in production.
- **Embedding caveat:** Automatic embedding depends on the configured embedding function/model and its runtime dependencies. Custom embeddings must use compatible dimensions and distance semantics.
- Not verified: vector recall, persistence guarantees, concurrency behavior, multi-node scalability, performance or production security.
