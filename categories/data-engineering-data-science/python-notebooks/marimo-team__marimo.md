---
repository: marimo-team/marimo
url: https://github.com/marimo-team/marimo
category: data-engineering-data-science
subcategory: python-notebooks
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P2 / T1 / E1 / Production-oriented.
---

# marimo-team/marimo

**GitHub:** [https://github.com/marimo-team/marimo](https://github.com/marimo-team/marimo)  
**Category:** data-engineering-data-science / python-notebooks  
**Source-report category:** 10. Data Engineering and Data Science  
**Stars in report (2026-12-02):** 23,800  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Reactive Python and SQL notebook stored as clean, Git-diffable pure .py files—eliminating Jupyter's hidden state, out-of-order execution errors, and JSON diff conflicts.

## Why it is useful

One pure-Python file serves four roles: reproducible research notebook, DuckDB/Polars SQL workbench, CLI Python script, and interactive deployed web app (or browser Pyodide/WASM notebook via molab).

## Core features

Static-analysis DAG execution (auto-runs dependent cells or marks stale in lazy mode, scrubs deleted variables); synchronized zero-callback UI widgets (mo.ui.slider, mo.ui.table); first-class mo.sql() executing DuckDB over dataframes, CSVs, Parquet, and lakehouses; PEP 723 inline dependency serialization + isolated venv sandboxes (uv compatible); marimo pair collaboration with Claude Code/Codex/OpenCode; one-command Jupyter .ipynb converter.

## Technology stack

Pure Python (marimo/), React/TS frontend (frontend/), Pyodide (pyodide/), DuckDB, Polars, Narwhals, Altair, Ruff; inline PEP 723 metadata directly sampled in examples/sql/duckdb_example.py (python>=3.12, altair==5.5.0, polars[pyarrow]==1.27.1, duckdb==1.2.2, sqlglot==26.13.0).

## Architecture

AST static dependency analyzer builds a reactive execution graph across @app.cell functions, coordinating Python kernel state with a WebSocket UI and embedded DuckDB SQL driver.

## Installation and quick start

pip install "marimo[recommended]" (or conda install -c conda- forge marimo); run marimo tutorial intro.

## Practical use cases and integration

Reproducible ML experimentation, interactive DuckDB+Polars data exploration, self-contained internal analytics apps, and Git-reviewed data pipelines.

## Community and trend evidence

NumFOCUS affiliated project; featured in official DuckDB 1.5 docs; 23.8k stars and active open-source course ecosystem (marimo.io/for- learners).

## License and security

Apache-2.0; isolated sandbox venvs for script dependencies.

## Limitations and risks

Enforces single variable definition across cells (requires refactoring habits from Jupyter); UI table rendering of lazy DuckDBPyRelation objects currently relies on PyArrow via Narwhals (tracked in issue #9082).

## Engineering value score

9.37 / 10 (Usefulness: 9.5 | Popularity: P2 (C:9.0) | Trend: T1 (A:9.8) — U:9.5 P:9.6 I:9.3 Q:9.2 D:9.5 C:9.0 A:9.8 N:9.2 G:9.3 R:9.0).

## Evidence and audit status

Directly browsed GitHub repo, raw examples/sql/duckdb_example.py, issues, discussions, and DuckDB docs (github.com/marimo-team/marimo). README, source script, and PEP 723 dependencies verified; runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
