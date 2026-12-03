---
repository: meilisearch/meilisearch
url: https://github.com/meilisearch/meilisearch
category: rag-knowledge-systems
subcategory: search-engines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, Cargo.toml and MIT/BUSL/OpenLDAP license files inspected
---

# meilisearch/meilisearch

**GitHub:** [https://github.com/meilisearch/meilisearch](https://github.com/meilisearch/meilisearch)  
**Category:** RAG and knowledge systems / developer-focused search engine  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rust workspace, search capability descriptions and component-level licensing. No Meilisearch server or search index was run.

## Technology stack

- **Primary language:** Rust 2021 edition.
- **Build/workspace:** Cargo multi-crate workspace; inspected package version is 1.60.0.
- **Core components:** HTTP server, indexing/search engine, filter parser, scheduler, authentication/types, dump and snapshot utilities, file store and route layers.
- **Search capabilities:** Full-text search, typo tolerance, ranking, sorting, faceting/filtering, vector/semantic and hybrid search are described by the README.
- **License:** Split/composite. The root license states that most code is MIT; Enterprise Edition code in the designated enterprise folders is under Business Source License 1.1; the `heed` LMDB connector carries an OpenLDAP Public License notice.

## Core features

- Provides a fast search engine that can be embedded into applications through an HTTP API.
- Supports typo-tolerant full-text search with configurable ranking and sortable/filterable/facetable fields.
- Includes semantic/vector and hybrid search paths for AI retrieval.
- Provides federated search across multiple indexes and geospatial search, according to the README.
- Supports indexing and search workflows with a Rust-based server and client ecosystem.
- Offers managed cloud services separately from the self-hosted open-source server.

## Why and how it is useful

Meilisearch is useful when an application needs fast, typo-tolerant search with simple API integration and relevant results by default. Its semantic and hybrid features can extend the same search service to retrieval use cases, while the developer-focused setup can be simpler than administering a more complex search cluster.

## Evidence and verification status

- [Upstream README](https://github.com/meilisearch/meilisearch/blob/main/README.md)
- [Cargo workspace manifest](https://github.com/meilisearch/meilisearch/blob/main/Cargo.toml)
- [Root license map](https://github.com/meilisearch/meilisearch/blob/main/LICENSE)
- [MIT license](https://github.com/meilisearch/meilisearch/blob/main/LICENSE-MIT)
- [Enterprise BSL 1.1 terms](https://github.com/meilisearch/meilisearch/blob/main/LICENSE-EE)
- [OpenLDAP license](https://github.com/meilisearch/meilisearch/blob/main/LICENSE-OPENLDAP)
- Verified: Rust package/version, workspace modules, README search features and each named license component.
- **Critical license caveat:** The root notice reports multiple licensing components. MIT applies to non-EE code; specifically marked Enterprise Edition code is under BUSL 1.1, whose inspected additional grant allows non-production use and requires a commercial agreement for production use. The `heed` connector has an OpenLDAP license. Check file headers and the license map for redistributed builds.
- **Search-quality caveat:** Typo tolerance, ranking and semantic relevance depend on schema, tokenizer, settings, corpus and query distribution. No relevance benchmark was run.
- Not verified: index consistency, search relevance, vector recall, performance, enterprise feature licensing or production deployment.
