# SAP/sap-commerce-db-sync

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/sap-commerce-db-sync
- Default branch: main-jdk21
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:24:26+00:00

## Project purpose

SAP Commerce DB Sync performs table-to-table replication in single-directionally manner between two SAP Commerce instances (onPrem to Cloud) or between SAP Commerce and an external database.

## Why this project is used

SAP Commerce extensions to perform table-to-table replication in single-directionally manner between two SAP Commerce instances or between SAP Commerce and an external database.

## Core features

- Database Connectivity: Database Connectivity
  - Evidence: README.md#Features Overview
- Multipe supported databases: Oracle, MySQL, HANA, MSSQL, PostgreSQL: Multipe supported databases: Oracle, MySQL, HANA, MSSQL, PostgreSQL
  - Evidence: README.md#Features Overview
- UI based connection validation: UI based connection validation
  - Evidence: README.md#Features Overview
- Schema Differences: Schema Differences
  - Evidence: README.md#Features Overview
- UI based schema differences detector: UI based schema differences detector
  - Evidence: README.md#Features Overview
- Automated target schema adaption: Automated target schema adaption
  - Evidence: README.md#Features Overview
- Table creation / removal: Table creation / removal
  - Evidence: README.md#Features Overview
- Column creation / removal: Column creation / removal
  - Evidence: README.md#Features Overview
- Configurable behaviour: Configurable behaviour
  - Evidence: README.md#Features Overview
- UI based copy trigger: UI based copy trigger
  - Evidence: README.md#Features Overview
- Configurable target table truncation: Configurable target table truncation
  - Evidence: README.md#Features Overview
- Configurable index disabling: Configurable index disabling
  - Evidence: README.md#Features Overview
- Read/write batching with configurable sizes: Read/write batching with configurable sizes
  - Evidence: README.md#Features Overview
- Copy parallelization: Copy parallelization
  - Evidence: README.md#Features Overview
- Cluster awareness: Cluster awareness
  - Evidence: README.md#Features Overview

## Technology stack

- Languages: Java, JavaScript, PLSQL, TSQL, PLpgSQL, Groovy, CSS
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: commercedbsync/src/com/sap/cx/boosters/commercedbsync/adapter/DataRepositoryAdapter.java, commercedbsync/src/com/sap/cx/boosters/commercedbsync/adapter/impl/ContextualDataRepositoryAdapter.java, commercedbsync/src/com/sap/cx/boosters/commercedbsync/anonymizer/AnonymizeFunctions.java, commercedbsync/src/com/sap/cx/boosters/commercedbsync/anonymizer/AnonymizerConfigurator.java

## Setup and usage

- Getting started: * User Guide for Data Replication Go through the details about Data replication between SAP Commerce Cloud and an external database.
- Getting started: * User Guide for Data Migration When ready to start the migration activities, follow the instructions in the User Guide to trigger the data migration.
- Getting started: * Configuration Guide The extensions ship with a default configuration that may need to be adjusted depending on the desired behaviour. This guide explains how different features and behaviours can be configured.
- Getting started: * Security Guide A data migration typically features sensitive data and uses delicate system access. Make sure you have read the Security Guide before you proceed with any migration activities and thereby acknowledge the security recommendations stated in the guide.
- Getting started: * Performance Guide Performance is crucial for any data migration, not only for large databases but also generally to reduce the time of the cut-over window. The performance guide explains the basic concept of performance tuning and also provides benchmarks that will give you an impression of how to estimate the cutover time window.
- Getting started: * Developer Guide If you want to contribute please read this guide.
- Getting started: * Troubleshooting Guide A collection of common problems and how to tackle them.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP/sap-commerce-db-sync/blob/main-jdk21/README.md
- README SHA: be04ca44f678dd0ff4353aac19892e441206c5ad
- Manifests: none
- Sampled source files: commercedbsync/src/com/sap/cx/boosters/commercedbsync/adapter/DataRepositoryAdapter.java, commercedbsync/src/com/sap/cx/boosters/commercedbsync/adapter/impl/ContextualDataRepositoryAdapter.java, commercedbsync/src/com/sap/cx/boosters/commercedbsync/anonymizer/AnonymizeFunctions.java, commercedbsync/src/com/sap/cx/boosters/commercedbsync/anonymizer/AnonymizerConfigurator.java
- Git tree state: captured
- Evidence fingerprint: 015c655ddce893505a19a1525686cf410a312a0b553c19dc7cf870fde2a84c82

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
