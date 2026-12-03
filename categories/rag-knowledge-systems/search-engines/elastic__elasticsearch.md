---
repository: elastic/elasticsearch
url: https://github.com/elastic/elasticsearch
category: rag-knowledge-systems
subcategory: search-engines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README.asciidoc, build.gradle, LICENSE.txt and repository license map inspected
---

# elastic/elasticsearch

**GitHub:** [https://github.com/elastic/elasticsearch](https://github.com/elastic/elasticsearch)  
**Category:** RAG and knowledge systems / distributed search, analytics and vector database  
**Default branch:** `main`  
**Audit status:** Manual static review of the AsciiDoc project overview, Gradle build and per-directory licensing map. No Elasticsearch node, index or query workload was deployed.

## Technology stack

- **Language/runtime:** JVM-based Java search engine with the Lucene search library at its core.
- **Build:** Large multi-module Gradle project with Elastic-specific build plugins and distribution tasks.
- **Search/data model:** Distributed indexing and search over text and structured documents, with support for vector search and analytics.
- **Observability integrations:** Repository README lists log search, metrics and application-performance monitoring as use cases.
- **Deployment:** Self-managed distributions and Elastic Cloud managed deployments are documented separately.
- **License:** Per-file/per-directory licensing. The root `LICENSE.txt` states that the default source license is a triple license under AGPL-3.0-only, SSPL v1 or Elastic License 2.0, unless a file header specifies another compatible license. It also identifies Apache-2.0-compatible exceptions; code under `x-pack` is solely under Elastic License 2.0.

## Core features

- Distributed full-text search and relevance ranking at near-real-time indexing/query time.
- Search and analytics over large datasets, with aggregations and structured filtering.
- Vector search and retrieval support for semantic search and RAG applications.
- Can serve as a data store and query engine for logs, metrics, security events and application performance monitoring.
- Supports self-managed and Elastic Cloud deployment options.
- Provides APIs and clients for indexing, managing and querying documents.

## Why and how it is useful

Elasticsearch is useful when applications need a distributed search engine with full-text relevance, filtering, analytics and vector retrieval in one platform. In RAG architectures it can provide hybrid retrieval over text and vector fields, while its aggregation and observability capabilities also support log and metrics exploration.

## Evidence and verification status

- [Upstream README.asciidoc](https://github.com/elastic/elasticsearch/blob/main/README.asciidoc)
- [Root Gradle build](https://github.com/elastic/elasticsearch/blob/main/build.gradle)
- [Repository license map](https://github.com/elastic/elasticsearch/blob/main/LICENSE.txt)
- [Official documentation](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)
- Verified: repository documentation path, search/vector/analytics positioning, Gradle build structure, and the exact repository-level licensing distinction.
- **Critical license caveat:** Do not label Elasticsearch as simply Apache-2.0 or simply AGPL. The repository license map specifies a default triple-license for most files, Apache-compatible exceptions where marked, and Elastic License 2.0-only coverage within `x-pack`. Review the header and applicable license for the exact files and distribution you use.
- **Distribution caveat:** The README distinguishes self-managed software from Elastic Cloud. Product subscriptions and managed offerings can have separate features and terms.
- **Local setup caveat:** The README labels its quick local Docker setup for development/testing only and warns that the example disables HTTPS; it is not a production deployment recipe.
- Not verified: indexing/search correctness, vector recall, security configuration, multi-node resilience, cluster performance, license clearance for a derivative distribution or production operation.
