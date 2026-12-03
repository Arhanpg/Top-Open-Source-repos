---
repository: lancedb/lancedb
url: https://github.com/lancedb/lancedb
category: rag-knowledge-systems
subcategory: vector-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-04
verification_scope: README, Cargo.toml, Python pyproject.toml and Apache-2.0 LICENSE inspected
---

# lancedb/lancedb

**GitHub:** [https://github.com/lancedb/lancedb](https://github.com/lancedb/lancedb)  
**Category:** RAG and knowledge systems / embedded vector database and multimodal lakehouse  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rust/Python/Node workspace, Lance format dependency, product boundary and license. No vector index, multimodal dataset or query benchmark was run.

## Technology stack

- **Core implementation:** Rust workspace using the Rust 2024 edition; inspected `lancedb` crate version is 0.43.0-beta.3.
- **Rust toolchain:** Workspace declares Rust 1.98.0 as its minimum supported version in the inspected manifest.
- **Storage format:** Built on the Lance columnar format; the workspace manifest references Lance 16.0.0-beta.7 components.
- **Python API:** `lancedb` package, Python 3.11+; uses PyArrow, NumPy, Pydantic and the Rust implementation.
- **Other APIs:** Workspace includes Node.js and Java bindings/packages.
- **License:** Apache-2.0 for the inspected open-source repository.

## Core features

- Provides embedded vector search and data management for AI/ML applications.
- Supports vector similarity, full-text search and SQL querying.
- Stores and queries vectors, metadata and multimodal data such as text, images, video and point-cloud content, according to the README.
- Supports zero-copy data access, versioning and GPU-assisted index building as described by the project.
- Uses Lance columnar storage for efficient multimodal and analytical workloads.
- Distinguishes the open-source embedded product from LanceDB Enterprise distributed search/indexing and maintenance features.

## Why and how it is useful

LanceDB is useful when an AI application needs vector retrieval alongside multimodal data storage and analytical access. Its embedded model can reduce infrastructure requirements for local or application-integrated RAG, while the Lance format provides a columnar data foundation for larger multimodal datasets.

## Evidence and verification status

- [Upstream README](https://github.com/lancedb/lancedb/blob/main/README.md)
- [Cargo workspace](https://github.com/lancedb/lancedb/blob/main/Cargo.toml)
- [Rust package manifest](https://github.com/lancedb/lancedb/blob/main/rust/lancedb/Cargo.toml)
- [Python package manifest](https://github.com/lancedb/lancedb/blob/main/python/pyproject.toml)
- [LICENSE](https://github.com/lancedb/lancedb/blob/main/LICENSE)
- Verified: Rust crate version, edition/MSRV, Lance format dependency version, Python version floor, multi-language workspace, README feature claims and Apache-2.0 license.
- **Maturity caveat:** The inspected Python package metadata marks the project as Alpha, and the Rust crate is 0.43.0-beta.3 with Lance 16.0.0-beta.7 components. Match package versions and use release notes before adopting a development branch in production.
- **Product boundary:** The README distinguishes the open-source embedded product from LanceDB Enterprise's distributed search/indexing/maintenance features. Do not assume all enterprise capabilities are included in the open-source embedded package.
- Not verified: vector recall, multimodal ingestion, index build performance, GPU availability, data versioning semantics or distributed production behavior.
