---
repository: pola-rs/polars
url: https://github.com/pola-rs/polars
category: data-engineering-data-science
subcategory: dataframes
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, Rust workspace metadata and MIT LICENSE inspected
---

# pola-rs/polars

**GitHub:** [https://github.com/pola-rs/polars](https://github.com/pola-rs/polars)  
**Category:** Data engineering and data science / DataFrame query engine  
**Default branch:** `main`  
**Audit status:** Manual static review of the Rust query engine, language APIs, workspace metadata and license. No DataFrame workload, GPU query or benchmark was run.

## Technology stack

- **Core implementation:** Rust workspace; inspected workspace package version 0.55.1 and Rust 2024 edition.
- **Interfaces:** Python, Rust, Node.js, R and SQL APIs are linked from the README.
- **Execution engine:** Multi-threaded, vectorized/SIMD query processing, with a shared optimizer for DataFrame expressions and SQL.
- **Interoperability:** Apache Arrow columnar format and integrations for external data systems.
- **Advanced capabilities:** Lazy query planning, streaming/out-of-core execution, optional disk spilling and optional NVIDIA GPU acceleration.
- **License:** MIT.

## Core features

- Provides an analytical query engine for working with tabular data through DataFrame expressions or SQL.
- Uses a common optimizer and execution engine for both query styles.
- Offers lazy execution, expression composition and parallel/vectorized processing.
- Supports extending I/O and expressions through native plugins.
- Can spill operations to disk when they exceed available memory.
- Offers optional GPU acceleration and Arrow-based data interchange.

## Why and how it is useful

Polars is useful for data cleaning, feature engineering, analytical transformations and ETL workloads where a fast columnar DataFrame engine is preferred. Its Rust implementation and lazy optimizer can make it suitable for larger-than-memory workflows, while Python and SQL interfaces fit into common data-science and analytics stacks.

## Evidence and verification status

- [Upstream README](https://github.com/pola-rs/polars/blob/main/README.md)
- [Rust workspace manifest](https://github.com/pola-rs/polars/blob/main/Cargo.toml)
- [LICENSE](https://github.com/pola-rs/polars/blob/main/LICENSE)
- [Python API documentation](https://docs.pola.rs/api/python/stable/reference/index.html)
- Verified: workspace version/edition, Rust implementation, Python/R/Node/Rust/SQL APIs, optimizer, SIMD/parallel execution, spill-to-disk and GPU positioning, MIT license.
- **Performance caveat:** “Extremely fast” and GPU acceleration are project positioning; the actual outcome depends on workload, dataset, hardware and selected engine features. No benchmarks were reproduced.
- **GPU caveat:** GPU execution is optional and hardware/backend dependent; it is not implied by a standard CPU installation.
- Not verified: query correctness for a specific dataset, GPU support on a target system, spill behavior, memory footprint or throughput.
