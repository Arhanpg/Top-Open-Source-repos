---
repository: marimo-team/marimo
url: https://github.com/marimo-team/marimo
category: data-engineering-data-science
subcategory: python-notebooks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, Apache-2.0 LICENSE and frontend workspace metadata inspected
---

# marimo-team/marimo

**GitHub:** [https://github.com/marimo-team/marimo](https://github.com/marimo-team/marimo)  
**Category:** Data engineering and data science / reactive Python notebooks and apps  
**Default branch:** `main`  
**Audit status:** Manual static review of the notebook execution model, Python package manifest, frontend workspace and license. No notebook, editor server or deployed app was run.

## Technology stack

- **Language/runtime:** Python 3.11+; package version 0.26.0 in the inspected `pyproject.toml`.
- **Backend:** Python package with Starlette/Uvicorn, reactive dependency management, SQL/dataframe integration and CLI.
- **Frontend:** JavaScript/TypeScript frontend workspace built with pnpm.
- **Data stack:** Narwhals, SQL support, dataframe integrations and interactive UI elements.
- **Execution modes:** Interactive editor, executable Python scripts, deployable web apps, slides and browser/WebAssembly workflows are described by the README.
- **License:** Apache-2.0.

## Core features

- Provides reactive Python notebooks where running a cell updates dependent cells and tracks stale results.
- Stores notebooks as pure Python `.py` files, making them reviewable and Git-friendly.
- Supports SQL queries against dataframes, databases, warehouses and lakehouses.
- Includes interactive UI elements such as sliders, tables and plots that can be bound to Python.
- Supports reproducible execution, package management, parameterized scripts and pytest-based notebook tests.
- Allows notebooks to be deployed as interactive apps/slides or executed in the browser through WebAssembly.
- Includes AI-assisted editor features and workflows for pairing with coding agents.

## Why and how it is useful

Marimo is useful for data scientists and engineers who want notebook interactivity while keeping work in ordinary Python files suitable for code review and version control. Its reactive execution model and script/app deployment options help bridge exploratory analysis and reusable data applications.

## Evidence and verification status

- [Upstream README](https://github.com/marimo-team/marimo/blob/main/README.md)
- [Python package metadata](https://github.com/marimo-team/marimo/blob/main/pyproject.toml)
- [LICENSE](https://github.com/marimo-team/marimo/blob/main/LICENSE)
- [Frontend package manifest](https://github.com/marimo-team/marimo/blob/main/package.json)
- Verified: Python minimum, package version, backend/frontend architecture, pure-Python notebook format, reactivity, SQL/app/script features and Apache-2.0 license.
- **Compatibility caveat:** The inspected release requires Python 3.11+. Optional integrations and frontend tooling have their own requirements; consult the release-specific installation guide.
- **Deployment caveat:** A notebook run locally and an app exposed on the web have different security boundaries. Review authentication, network exposure, secrets and data-access permissions before publishing an interactive app.
- Not verified: reactive execution correctness, notebook reproducibility, browser/WASM parity, AI features, access controls or production deployment.
