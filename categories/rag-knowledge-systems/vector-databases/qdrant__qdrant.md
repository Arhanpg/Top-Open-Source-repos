---
repository: qdrant/qdrant
url: https://github.com/qdrant/qdrant
category: rag-knowledge-systems
subcategory: vector-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Production-oriented.
---

# qdrant/qdrant

**GitHub:** [https://github.com/qdrant/qdrant](https://github.com/qdrant/qdrant)  
**Category:** rag-knowledge-systems / vector-databases  
**Source-report category:** 4. RAG and Knowledge Systems  
**Stars in report (2026-12-02):** 35,900  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Dedicated Rust-native vector search engine and retrieval database combining dense + sparse vectors, rich JSON payload filtering, and aggressive memory quantization without JVM or multi-service operational sprawl.

## Why it is useful

Offers a clean operational gradient across embedded in-process use (Qdrant Edge), single Rust binary/Docker container, and sharded/replicated distributed clusters.

## Core features

Hybrid dense+sparse prefetch with RRF and DBSF fusion + ColBERT multi-vector rescoring; Scalar (4×), Binary (1/1.5/2-bit: 32×/24×/16×), Product (64×), and TurboQuant (32×) quantization cutting RAM up to 97% (vendor figure) with full-precision rescoring; JSON payload filtering (keyword, full-text, geo, numeric); tiered is_tenant multitenancy; official pgvector migration container.

## Technology stack

Rust (src/, lib/, Cargo benches, Tonic gRPC, Tokio async runtime), OpenAPI specs (openapi/), Python/JS/Go/Rust clients (qdrant-client>=1.19.0, fastembed>=0.8.0), Docker, Nix.

## Architecture

Modular Rust crate layout separating storage segments, HNSW/quantization indexes, Raft consensus (tests/consensus_tests), Tonic gRPC (lib/api/src/grpc/proto/), REST OpenAPI, and optional Tracy/Tokio-console profiling.

## Installation and quick start

docker run -p 6333:6333 qdrant/qdrant (server) or pip install qdrant-edge / qdrant-client for embedded EdgeShard local usage.

## Practical use cases and integration

Filtered enterprise RAG, multi-tenant SaaS semantic search, hybrid Docling+FastEmbed+Qdrant pipelines, and migration target when pgvector write/scale limits hit.

## Community and trend evidence

Top-recommended dedicated retrieval engine in vdf.ai's 2026 10-DB RAG comparison; featured in Docling official tutorials and dev.to hands-on guides.

## License and security

Apache-2.0; note default docker run launches unauthenticated on all interfaces—configure API keys/JWT (tests/auth_tests) before production exposure.

## Limitations and risks

Quantization trades minor recall for memory savings (mitigated via oversampling/rescoring); requires synchronizing with Postgres via dual-writes or CDC if Postgres remains primary source of truth.

## Engineering value score

9.37 / 10 (Usefulness: 9.5 | Popularity: P2 (C:9.3) | Trend: T1 (A:9.6) — U:9.5 P:9.5 I:9.2 Q:9.4 D:9.4 C:9.3 A:9.6 N:8.8 G:9.6 R:8.8).

## Evidence and audit status

Directly browsed GitHub repo, DEVELOPMENT.md, migration docs, and vdf.ai comparison (github.com/qdrant/qdrant, vdf.ai). README, build deps, and architecture verified; raw Cargo.toml and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
