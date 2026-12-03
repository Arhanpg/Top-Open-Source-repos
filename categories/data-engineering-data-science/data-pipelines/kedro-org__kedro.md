---
repository: kedro-org/kedro
url: https://github.com/kedro-org/kedro
category: data-engineering-data-science
subcategory: data-pipelines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, Apache-2.0 LICENSE.md and package/plugin metadata inspected
---

# kedro-org/kedro

**GitHub:** [https://github.com/kedro-org/kedro](https://github.com/kedro-org/kedro)  
**Category:** Data engineering and data science / reproducible data pipelines  
**Default branch:** `main`  
**Audit status:** Manual static review of the pipeline framework, Python package metadata, project/plugin model and license. No Kedro project was scaffolded or executed.

## Technology stack

- **Language/runtime:** Python 3.11+.
- **Package/build:** Setuptools-based Python package `kedro`; project version is dynamically resolved.
- **Core dependencies:** Click, Cookiecutter, Dynaconf, fsspec, GitPython, OmegaConf, PyYAML and Rich.
- **Pipeline ecosystem:** Nodes, modular pipelines, data catalogues, datasets, configuration and CLI hooks.
- **Optional extras:** Testing, documentation, Jupyter, benchmarking, FastAPI/server support, Pydantic and Pandera integrations.
- **License:** Apache-2.0.

## Core features

- Provides a framework for building modular, reproducible and maintainable data engineering and data science pipelines.
- Separates pipeline nodes, pipeline composition, configuration and input/output datasets.
- Uses a data catalogue to manage data sources and outputs.
- Supports project scaffolding and modular pipeline organization.
- Provides CLI commands and plugin entry points to extend project behavior.
- Includes testing, documentation, Jupyter and benchmark extras.

## Why and how it is useful

Kedro is useful for teams that want software-engineering structure around data workflows: reusable nodes, explicit datasets, configuration, pipeline composition and tests. It can be used for ETL/ELT, model preparation and data-science workflows where reproducibility and maintainability matter.

## Evidence and verification status

- [Upstream README](https://github.com/kedro-org/kedro/blob/main/README.md)
- [Package metadata](https://github.com/kedro-org/kedro/blob/main/pyproject.toml)
- [LICENSE.md](https://github.com/kedro-org/kedro/blob/main/LICENSE.md)
- [Official documentation](https://docs.kedro.org/)
- Verified: Python minimum, package dependencies/extras, production-stable classifier, pipeline purpose and Apache-2.0 license.
- **Version caveat:** Version is dynamically generated and may differ between the current branch and published PyPI release. Follow the release-specific documentation for plugin compatibility.
- **Telemetry caveat:** The core package declares `kedro-telemetry` as a dependency. Review the official telemetry documentation and configuration if project metadata or usage telemetry is material to your environment.
- Not verified: scaffolding, pipeline execution, dataset connectors, plugin compatibility, telemetry behavior or runtime performance.
