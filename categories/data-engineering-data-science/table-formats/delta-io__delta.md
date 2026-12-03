---
repository: delta-io/delta
url: https://github.com/delta-io/delta
category: data-engineering-data-science
subcategory: table-formats
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, build.sbt, Apache-2.0 LICENSE.txt and compatibility statements inspected
---

# delta-io/delta

**GitHub:** [https://github.com/delta-io/delta](https://github.com/delta-io/delta)  
**Category:** Data engineering and data science / transactional lakehouse table format  
**Default branch:** `master`  
**Audit status:** Manual static review of the Delta Lake storage framework, Scala/SBT build, API and engine integrations, compatibility notes and license. No Spark job, Delta table or transaction protocol test was executed.

## Technology stack

- **Primary implementation:** Scala and JVM libraries; `build.sbt` configures Scala 2.13.17 in the inspected source snapshot.
- **Core execution engine:** Apache Spark integrations and Delta transaction log implementation.
- **Other integration paths:** README links to PrestoDB, Flink, Trino, Hive and Delta Standalone; Rust-based Delta APIs are maintained in the separate `delta-rs` repository.
- **Language APIs:** Scala, Java and Python APIs are documented; Rust and Ruby bindings are available through the separate Delta Rust project.
- **Build:** SBT multi-module build with Spark/Hadoop/Parquet/connector compatibility configuration.
- **License:** Apache-2.0.

## Core features

- Provides an open-source storage framework for building lakehouse architectures.
- Implements the Delta transaction log protocol to provide ACID transactional guarantees for table operations.
- Supports reading/writing Delta tables from Spark and integrations with other compute engines.
- Includes Delta Standalone for JVM applications and references the Rust implementation for lower-level access and additional bindings.
- Supports batch and streaming data workflows through the Spark integration.
- Provides a documented release and compatibility matrix for Spark/Delta versions.

## Why and how it is useful

Delta Lake is useful when a lakehouse platform needs transactional table semantics on data-lake storage while keeping compute and storage layers decoupled. It is commonly used with Spark but can be accessed from other engines through compatible connectors or Delta APIs.

## Evidence and verification status

- [Upstream README](https://github.com/delta-io/delta/blob/master/README.md)
- [SBT build](https://github.com/delta-io/delta/blob/master/build.sbt)
- [LICENSE.txt](https://github.com/delta-io/delta/blob/master/LICENSE.txt)
- [Delta protocol documentation](https://github.com/delta-io/delta/blob/master/PROTOCOL.md)
- Verified: supported API/engine list, Scala version, SBT build, transaction-log framing, API compatibility guidance and Apache-2.0 license.
- **Compatibility caveat:** The README distinguishes stable public Java/Scala/Python APIs from internal classes and warns that protocol reader/writer versions govern forward compatibility. Check the release matrix for the selected Spark/Delta combination.
- **Ecosystem boundary:** `delta`, `delta-rs`, `delta-sharing` and other related repositories are separate components with different implementations and release cycles.
- Not verified: ACID behavior, streaming consistency, cross-engine interoperability, protocol compatibility, performance or production reliability.
