---
repository: apache/iceberg
url: https://github.com/apache/iceberg
category: data-engineering-data-science
subcategory: table-formats
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gradle build/properties, Apache LICENSE and engine integration modules inspected
---

# apache/iceberg

**GitHub:** [https://github.com/apache/iceberg](https://github.com/apache/iceberg)  
**Category:** Data engineering and data science / open table format for analytics  
**Default branch:** `main`  
**Audit status:** Manual static review of the table-format project, Java/Scala build, engine integration modules and Apache license. No Iceberg table, catalog or processing-engine connector was deployed.

## Technology stack

- **Primary implementation:** Java; Gradle multi-module build.
- **Build/runtime baseline:** README lists Java 17 or 21 for building the project; Scala 2.13 support is configured in the inspected Gradle properties.
- **Core modules:** Common utilities, API, core implementation, Parquet, Arrow, ORC, Hive metastore and direct JVM data access.
- **Engine integrations:** Spark, Flink, Hive/MapReduce and related modules; integrations for other engines such as Trino/Presto are maintained in their respective projects.
- **License:** Apache-2.0.

## Core features

- Defines an open table format for large analytic tables, allowing multiple query engines to work safely with the same tables.
- Provides a stable format specification and a reference Java implementation.
- Separates the public API and core implementation from optional file-format and engine-specific modules.
- Provides integrations for Spark and Flink, plus Hive/MapReduce support.
- Supports multi-engine lakehouse architectures in which storage and compute engines can evolve independently.

## Why and how it is useful

Apache Iceberg is useful for data lakes and lakehouse platforms that need reliable table semantics across multiple query engines. It allows teams to avoid binding table metadata and access patterns to one processing engine, while giving platform teams a shared format contract for analytics workloads.

## Evidence and verification status

- [Upstream README](https://github.com/apache/iceberg/blob/main/README.md)
- [Root Gradle build](https://github.com/apache/iceberg/blob/main/build.gradle)
- [Gradle properties](https://github.com/apache/iceberg/blob/main/gradle.properties)
- [LICENSE](https://github.com/apache/iceberg/blob/main/LICENSE)
- Verified: project purpose, specification status, Java 17/21 build guidance, module structure, Spark/Flink/Hive integrations and Apache-2.0 license.
- **Compatibility caveat:** Spark, Flink, Hive, Scala and catalog compatibility are version-specific. Follow Iceberg's multi-engine compatibility matrix and select a runtime/shaded artifact compatible with the chosen engine.
- **Build/test caveat:** The README states that integration tests require Docker. A source build alone does not verify a particular engine/storage integration.
- Not verified: format-spec correctness, concurrent write behavior, catalog compatibility, engine interoperability, performance or production operations.
