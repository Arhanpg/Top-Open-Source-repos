---
repository: duckdb/pg_duckdb
url: https://github.com/duckdb/pg_duckdb
category: data-engineering-data-science
subcategory: analytics-database-extensions
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Actively developed.
---

# duckdb/pg_duckdb

**GitHub:** [https://github.com/duckdb/pg_duckdb](https://github.com/duckdb/pg_duckdb)  
**Category:** data-engineering-data-science / analytics-database-extensions  
**Source-report category:** 10. Data Engineering and Data Science  
**Stars in report (2026-12-02):** 3,300  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Embeds DuckDB's columnar-vectorized analytical execution engine directly inside PostgreSQL, accelerating OLAP aggregations and enabling SQL joins between live Postgres OLTP tables and external S3/GCS/R2 Parquet, Iceberg, and Delta Lake files with zero ETL exports.

## Why it is useful

Avoids standing up a separate data warehouse for medium-scale analytical apps, letting PostgreSQL run OLTP + Vector (pgvector) + Lakehouse OLAP (pg_duckdb) together.

## Core features

Transparent query acceleration via SET duckdb.force_execution = true;; direct S3/GCS/Azure/R2 secrets & read_parquet()/read_csv() SQL queries; live JOINs between Postgres tables and remote Parquet; Apache Iceberg time-travel (iceberg_scan), Delta Lake schema evolution (delta_scan), and DuckLake support; optional MotherDuck hybrid cloud compute.

## Technology stack

C/C++ PostgreSQL extension + embedded DuckDB engine, Docker (pgduckdb/pgduckdb:18-v1.2.2), optional Hydra CLI.

## Architecture

Hooks into PostgreSQL's planner/executor to dispatch analytical query plans onto DuckDB's vectorized execution engine while sharing Postgres transaction boundaries and secrets.

## Installation and quick start

docker run -d -e POSTGRES_PASSWORD=duckdb pgduckdb/pgduckdb:18-v1.2.2 or compile via git clone https://github.com/duckdb/pg_duckdb && cd pg_duckdb && make install.

## Practical use cases and integration

SaaS customer-facing analytics dashboards, zero- ETL lakehouse joins, and local-first AI analytics combining pgvector + pg_duckdb.

## Community and trend evidence

Co-built by DuckDB Labs, Hydra, and MotherDuck; 3.3k stars alongside DuckDB 2.0's native Postgres scanner.

## License and security

MIT License; secrets managed via SQL duckdb.create_simple_secret().

## Limitations and risks

Advanced DuckDB nested types (STRUCT, MAP, UNION) require explicit duckdb.query() execution context; DuckDB table creation typically requires TEMP tables; not intended to replace petabyte distributed warehouses.

## Engineering value score

9.08 / 10 (Usefulness: 9.3 | Popularity: P3 (C:8.2) | Trend: T1 (A:9.2) — U:9.3 P:9.4 I:9.2 Q:9.0 D:8.8 C:8.2 A:9.2 N:9.2 G:9.5 R:8.8).

## Evidence and audit status

Directly browsed GitHub repo (github.com/duckdb/pg_duckdb). README, SQL usage, Docker tag, and type caveats verified; raw build files and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
