---
repository: neondatabase/neon
url: https://github.com/neondatabase/neon
category: databases-storage
subcategory: cloud-postgresql
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Cargo.toml, pyproject.toml, Apache-2.0 LICENSE and storage/compute architecture inspected
---

# neondatabase/neon

**GitHub:** [https://github.com/neondatabase/neon](https://github.com/neondatabase/neon)  
**Category:** Databases and storage / serverless PostgreSQL platform  
**Default branch:** `main`  
**Audit status:** Manual static review of the PostgreSQL-compatible compute layer, distributed storage architecture, Rust workspace and license. No Neon cluster, local development environment or database workload was run.

## Technology stack

- **Core implementation:** Rust workspace using the Rust 2024 edition.
- **Database engine:** PostgreSQL-derived compute nodes, designed to be stateless and backed by the Neon storage engine.
- **Storage layer:** Pageserver stores/manages PostgreSQL pages for compute; Safekeepers provide a redundant Write-Ahead Log (WAL) service.
- **Control plane:** Storage controller/broker, proxy, endpoint storage, safekeeper and pageserver components are present in the workspace.
- **Cloud integration:** Rust dependencies include AWS S3/KMS/identity and related cloud-storage clients.
- **Python tooling:** Root `pyproject.toml` is a test/development tooling environment (Python 3.11), not the primary database runtime.
- **License:** Apache-2.0.

## Core features

- Provides an open-source serverless PostgreSQL platform architecture.
- Separates compute from durable storage so compute nodes can be stateless and storage can scale independently.
- Uses a pageserver as the scalable storage backend and safekeepers as a redundant WAL service.
- Supports PostgreSQL clients and SQL tools such as psql and database GUI clients through the PostgreSQL protocol.
- Provides a local development mode for small experiments and testing code changes.

## Why and how it is useful

Neon is useful for teams building or studying a serverless PostgreSQL architecture where compute and storage scale separately. Its design can support database branching/ephemeral environments and elastic compute patterns, while keeping the familiar PostgreSQL client ecosystem. The repository is also a substantial reference for distributed PostgreSQL storage and WAL handling.

## Evidence and verification status

- [Upstream README](https://github.com/neondatabase/neon/blob/main/README.md)
- [Rust workspace manifest](https://github.com/neondatabase/neon/blob/main/Cargo.toml)
- [Python development/test environment](https://github.com/neondatabase/neon/blob/main/pyproject.toml)
- [LICENSE](https://github.com/neondatabase/neon/blob/main/LICENSE)
- [Developer documentation index](https://github.com/neondatabase/neon/blob/main/docs/SUMMARY.md)
- Verified: compute/storage separation, pageserver/safekeeper roles, Rust 2024 workspace structure, Python 3.11 test tools and Apache-2.0 license.
- **Architecture caveat:** The README describes a multi-service distributed database architecture. A local developer checkout is not equivalent to operating the managed Neon service or running a production-ready cluster.
- **Build caveat:** Local builds require Rust, PostgreSQL-related native dependencies and protocol/toolchain prerequisites. The README notes a recent `protoc` requirement and platform-specific build packages.
- Not verified: replication correctness, WAL durability, failover, storage consistency, latency, cloud deployment, database compatibility or production reliability.
