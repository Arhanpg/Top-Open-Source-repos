---
repository: dagster-io/dagster
url: https://github.com/dagster-io/dagster
category: ai-automation-workflows
subcategory: workflow-orchestration
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Python package metadata, CLI entry points and Apache-2.0 LICENSE inspected
---

# dagster-io/dagster

**GitHub:** [https://github.com/dagster-io/dagster](https://github.com/dagster-io/dagster)  
**Category:** AI automation and workflow systems / data asset orchestration  
**Default branch:** `master`  
**Audit status:** Manual static review of the asset-centric workflow model, core package manifest and license. No Dagster instance or asset materialization was run.

## Technology stack

- **Language/runtime:** Python 3.11 to below 3.15 in the inspected core package manifest.
- **Core package:** `dagster`, with CLI entry points `dagster` and `dagster-daemon`; separate webserver and integration packages are installed as needed.
- **Core services:** gRPC-based code locations, run coordination, daemon services, storage and metadata infrastructure.
- **Data platform integrations:** Separate packages for cloud warehouses, object stores, databases, dbt, ML and other data-system integrations.
- **Packaging:** Hatchling; monorepo with numerous packages under `python_modules/`.
- **License:** Apache-2.0.

## Core features

- Models data outputs as assets (tables, datasets, ML models, reports) defined through Python functions.
- Builds dependency/lineage graphs between assets and materializes them in the appropriate order.
- Provides scheduling, sensors, backfills, run management and retries for pipelines.
- Includes data observability, asset checks, metadata, lineage and cataloging.
- Supports local development and tests through to staging and production orchestration.
- Integrates with a wide range of data tools through modular packages.

## Why and how it is useful

Dagster is useful for data teams that want to treat datasets, tables and models as first-class assets with explicit dependencies, freshness and observability. Its declarative asset graph helps manage data products through development and production, and its testable Python programming model can integrate data quality checks into pipeline operations. Compared with task-first schedulers, its strongest organizing concept is the asset and its lineage.

## Evidence and verification status

- [Upstream README](https://github.com/dagster-io/dagster/blob/master/README.md)
- [Core package metadata](https://github.com/dagster-io/dagster/blob/master/python_modules/dagster/pyproject.toml)
- [Root LICENSE](https://github.com/dagster-io/dagster/blob/master/LICENSE)
- Verified: asset-centric project purpose, Python package version requirement, dependencies, CLI entries, package structure and Apache-2.0 license.
- **Compatibility caveat:** The inspected source package is a development build (`1!0+dev`), not a statement of the current stable PyPI version. Use the published package/version set and matching integration packages for deployment.
- **Architecture caveat:** Production deployments require decisions about daemon/webserver, run launcher, metadata/event storage, code locations and compute isolation.
- Not verified: materialization runs, asset lineage correctness, data quality checks, integration compatibility, throughput or production availability.
