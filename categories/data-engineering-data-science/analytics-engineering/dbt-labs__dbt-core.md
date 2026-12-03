---
repository: dbt-labs/dbt
legacy_repository_slug: dbt-labs/dbt-core
url: https://github.com/dbt-labs/dbt
category: data-engineering-data-science
subcategory: analytics-engineering
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: Current canonical repository README, pyproject.toml, Cargo.toml, Apache-2.0 LICENSE and v1 branch README inspected
---

# dbt-labs/dbt

**Current canonical repository:** [https://github.com/dbt-labs/dbt](https://github.com/dbt-labs/dbt)  
**Original catalogue candidate:** `dbt-labs/dbt-core`  
**Category:** Data engineering and data science / analytics engineering and SQL transformations  
**Default branch:** `main`  
**Audit status:** Manual static review after the original dbt-core repository moved. The current `main` branch contains the Rust-based dbt v2 rewrite; the earlier Python dbt v1 implementation is retained on branch `1.latest`. No dbt project was parsed, compiled or run.

## Technology stack

- **Current implementation (main):** Rust workspace with a large multi-crate architecture for parsing, SQL/Jinja-compatible compilation, DAG/runtime, adapters, tests, profiles, state and artifacts.
- **Legacy implementation:** Python dbt v1 source is retained on the `1.latest` branch.
- **Current project metadata:** Root `pyproject.toml` identifies package `dbt-core`, Apache-2.0 license and Python `>=3.9`; the main README states the v2 distribution is a self-contained binary and does not require a Python runtime.
- **Build:** Cargo workspace for current v2.
- **License:** Apache-2.0 for the inspected current repository source.

## Core features

- Enables analytics teams to define data transformations as SQL models and manage dependencies between those models.
- Parses, compiles and executes project models against supported data platforms.
- Builds a dependency graph/DAG, supports tests and documentation, and produces project artifacts for downstream lineage and analysis.
- The v2 README describes Parquet artifacts alongside JSON artifact compatibility, a stricter language specification and a new self-contained binary distribution.
- The v1 branch preserves the Python implementation and its familiar dbt project model.

## Why and how it is useful

dbt is useful for implementing analytics engineering practices around SQL transformations: modular models, dependency-aware execution, tests, documentation and repeatable warehouse changes. The repository now contains two materially different implementations, so developers must select the correct branch and runtime generation before following setup instructions or migrating a project.

## Evidence and verification status

- [Canonical upstream README](https://github.com/dbt-labs/dbt/blob/main/README.md)
- [Current project metadata](https://github.com/dbt-labs/dbt/blob/main/pyproject.toml)
- [Rust workspace](https://github.com/dbt-labs/dbt/blob/main/Cargo.toml)
- [Apache-2.0 LICENSE](https://github.com/dbt-labs/dbt/blob/main/LICENSE)
- [Legacy v1 branch README](https://github.com/dbt-labs/dbt/blob/1.latest/README.md)
- [Official dbt release notes](https://docs.getdbt.com/docs/dbt-versions/release-notes)
- Verified: repository move, current main-branch Rust workspace, package metadata/license, v2 binary positioning and v1 branch pointer.
- **Critical branch caveat:** The old `dbt-labs/dbt-core` repository has moved to `dbt-labs/dbt`. The current `main` is dbt v2 (Rust rewrite); Python dbt v1 development is on `1.latest`. Do not use main-branch build instructions as a drop-in description of the v1 Python implementation.
- **Product/license boundary:** The README says source code is Apache-2.0 while the dbt distribution includes dbt-specific customizations under a separate dbt Product License. Review the applicable terms for the binary/distribution you deploy.
- **Version caveat:** The package metadata classifies the current project as alpha. Check the current release/support status and adapter compatibility for the exact dbt version before adopting it in production.
- Not verified: compilation, adapter behavior, model output equivalence with v1, migration safety, runtime speed, warehouse support or artifact compatibility in a real project.
