---
repository: pgvector/pgvector
url: https://github.com/pgvector/pgvector
category: rag-knowledge-systems
subcategory: vector-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T2 / E1 / Production-oriented.
---

# pgvector/pgvector

**GitHub:** [https://github.com/pgvector/pgvector](https://github.com/pgvector/pgvector)  
**Category:** rag-knowledge-systems / vector-databases  
**Source-report category:** 4. RAG and Knowledge Systems  
**Stars in report (2026-12-02):** 23,900  
**License in report:** PostgreSQL License  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Adds exact and approximate vector similarity search (HNSW, IVFFlat) directly inside PostgreSQL 13+, letting teams run ACID transactions, relational joins, full-text search, and semantic RAG without deploying a separate vector database.

## Why it is useful

Eliminates dual-write consistency bugs and extra database operations for most small-to-medium SaaS and solo-developer RAG workloads that already run PostgreSQL, with v0.8+ iterative index scans addressing historical filtered-search recall drops.

## Core features

Four vector types (vector up to 2,000 dims, halfvec up to 4,000, bit up to 64,000, sparsevec up to 1,000 non-zeros); 6 distance metrics (<-> L2, <#> negative inner product, <=> cosine, <+> L1, <~> Hamming, <%> Jaccard); HNSW & IVFFlat indexes; v0.8+ strict_order / relaxed_order iterative scans; native SQL RRF hybrid search with Postgres FTS; list-partitioned multitenancy.

## Technology stack

Pure C (src/), SQL (sql/), TAP tests (test/), Makefile / Makefile.win, Dockerfile (PostgreSQL 19 / Debian Trixie directly inspected), plus 38+ official client repos (pgvector-python, pgvector-java, pgvector-go, pgvector-node).

## Architecture

Native PostgreSQL shared-library extension leveraging Postgres WAL, MVCC transactions, replication, and partitioning (or Citus/PgDog sharding).

## Installation and quick start

git clone --branch v0.8.7 https://github.com/pgvector/pgvector.git && cd pgvector && make && sudo make install (or docker run pgvector/pgvector:pg17), then CREATE EXTENSION vector;.

## Practical use cases and integration

Transactional RAG with Spring AI, Docling (docling- pgvector), DuckDB (pg_duckdb), and hybrid BM25+vector search inside one Postgres instance.

## Community and trend evidence

Top default Postgres choice in vdf.ai 2026 RAG vector DB evaluation; active commits across core C repo and 38 official language wrappers.

## License and security

PostgreSQL License (OSI-permissive, MIT-equivalent); inherits Postgres RBAC, RLS, and TLS security controls.

## Limitations and risks

Dimension caps (2,000 for vector, 4,000 for halfvec); HNSW builds slow sharply if exceeding maintenance_work_mem; very high write rates or massive scale require manual sharding or migration to Qdrant/Milvus.

## Engineering value score

9.26 / 10 (Usefulness: 9.6 | Popularity: P2 (C:9.5) | Trend: T2 (A:9.0) — U:9.6 P:9.8 I:8.4 Q:9.4 D:9.2 C:9.5 A:9.0 N:8.5 G:9.8 R:8.2).

## Evidence and audit status

Directly browsed GitHub repo, raw Dockerfile, and vdf.ai analysis (github.com/pgvector/pgvector). README, Dockerfile, and C/SQL layout verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
