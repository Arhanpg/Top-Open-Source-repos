---
repository: weaviate/weaviate
url: https://github.com/weaviate/weaviate
category: rag-knowledge-systems
subcategory: vector-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, go.mod, root LICENSE and LICENSE-BSD inspected
---

# weaviate/weaviate

**GitHub:** [https://github.com/weaviate/weaviate](https://github.com/weaviate/weaviate)  
**Category:** RAG and knowledge systems / cloud-native vector database  
**Default branch:** `main`  
**Audit status:** Manual static review of the Go vector database, model integration, deployment options and directory-specific licensing. No Weaviate service or embedding model was launched.

## Technology stack

- **Primary implementation:** Go.
- **Core data/search model:** Objects plus vectors, with similarity search, keyword filtering, hybrid search and reranking in a unified query interface.
- **Vectorization:** Supports integrated model providers for generating embeddings during import or caller-supplied precomputed vectors.
- **Deployment:** Docker, Kubernetes and Weaviate Cloud deployment paths are documented.
- **Operations/security:** README describes multi-tenancy, replication and role-based access control.
- **License:** Split license. Source outside `wl/` is BSD-3-Clause; code under `wl/` is enterprise-only under a separate Weaviate license.

## Core features

- Stores objects together with their vector representations for semantic search.
- Combines vector similarity search with keyword filtering and hybrid queries.
- Supports RAG, image/semantic search, recommendation, chatbot and content-classification workloads.
- Can generate embeddings through integrated model-provider modules or accept vectors calculated externally.
- Provides multi-tenancy, replication and RBAC for production deployments.
- Supports Docker, Kubernetes and cloud-hosted operation.

## Why and how it is useful

Weaviate is useful for RAG and semantic retrieval systems that need vector similarity together with object metadata, keyword search and filtering. Integrated vectorizers can simplify ingestion, while custom vectors allow an application to retain control of its own embedding model and preprocessing pipeline.

## Evidence and verification status

- [Upstream README](https://github.com/weaviate/weaviate/blob/main/README.md)
- [Go module](https://github.com/weaviate/weaviate/blob/main/go.mod)
- [Repository license map](https://github.com/weaviate/weaviate/blob/main/LICENSE)
- [BSD-3-Clause license](https://github.com/weaviate/weaviate/blob/main/LICENSE-BSD)
- [Official documentation](https://docs.weaviate.io/)
- Verified: Go module identity/dependency families, object/vector query model, integrated/custom vectorization, deployment options and split licensing text.
- **Critical license caveat:** The root `LICENSE` states that code outside `wl/` is BSD-3-Clause, while files under `wl/` are enterprise-only and require a separate enterprise license. Check the exact files and distribution before using or redistributing enterprise components.
- **Data-security caveat:** Production deployments should configure authentication, RBAC, tenant isolation, backups and network boundaries. Model-provider modules may send source content to external services when enabled.
- Not verified: vector recall, hybrid ranking quality, multi-tenant isolation, replication consistency, model-provider behavior or production security.
