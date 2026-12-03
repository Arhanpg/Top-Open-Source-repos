---
repository: duckdb/duckdb
url: https://github.com/duckdb/duckdb
category: data-engineering-data-science
subcategory: analytical-databases
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, root CMakeLists.txt, C++ standard declaration and MIT LICENSE inspected
---

# duckdb/duckdb

**GitHub:** [https://github.com/duckdb/duckdb](https://github.com/duckdb/duckdb)  
**Category:** Data engineering and data science / embedded analytical database  
**Default branch:** `main`  
**Audit status:** Manual static review of the analytical database, supported clients, input/connectors, build configuration and license. No database binary, extension or workload benchmark was run.

## Technology stack

- **Core implementation:** C++ with a CMake build system.
- **Compiler baseline:** C++17 or newer, as declared by the root CMake configuration and README.
- **Interfaces:** Standalone CLI plus clients for Python, R, Java, Rust, Go, WebAssembly and other environments.
- **Storage/query inputs:** CSV, Parquet, JSON and Excel, with remote file access including S3, HTTP(S), Azure and Google Cloud Storage.
- **Integration model:** In-process embedded database; optional extensions connect to other data sources and add functionality.
- **License:** MIT.

## Core features

- High-performance analytical SQL database that runs inside the calling application rather than requiring a separately managed database server.
- Supports analytical SQL including joins, nested/correlated subqueries, window functions and complex types.
- Reads and writes common analytics formats directly from files and remote object storage.
- Can attach to PostgreSQL, MySQL and SQLite to query or move data across engines.
- Supports open table formats including Apache Iceberg and Delta Lake through extensions.
- Provides a modular extension mechanism for additional formats, connectors, functions and types.

## Why and how it is useful

DuckDB is useful for local analytics, embedded OLAP, data exploration, ETL/ELT preprocessing, application analytics and test pipelines. It can query columnar files and dataframes without first loading everything into a separate server-based warehouse, making it a good fit for local and single-node data workflows.

## Evidence and verification status

- [Upstream README](https://github.com/duckdb/duckdb/blob/main/README.md)
- [Root CMake build](https://github.com/duckdb/duckdb/blob/main/CMakeLists.txt)
- [LICENSE](https://github.com/duckdb/duckdb/blob/main/LICENSE)
- Verified: in-process database positioning, clients, file/object-store formats, database attachments, extension model, C++17 build requirement and MIT license.
- **Extension caveat:** Core DuckDB and individual community/third-party extensions may have different dependencies, support levels or licenses. Review the selected extension independently before deployment or redistribution.
- **Workload caveat:** Performance depends on data shape, memory, storage, concurrency and query pattern. No benchmark numbers from the README were reproduced here.
- Not verified: SQL correctness for a specific workload, extension availability, multi-user production behavior, memory/disk performance or application compatibility.
