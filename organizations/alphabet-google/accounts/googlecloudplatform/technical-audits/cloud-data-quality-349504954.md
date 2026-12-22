# GoogleCloudPlatform/cloud-data-quality

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/cloud-data-quality
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:32:11+00:00

## Project purpose

CloudDQ is a cloud-native, declarative, and scalable Data Quality validation Command-Line Interface (CLI) application for Google BigQuery. CloudDQ allows users to define and schedule custom Data Quality checks across their BigQuery tables. Data Quality validation results will be available in another BigQuery table of their choice. Users can then build dashboards or consume data quality outputs programmatically and monitor data quality from the dashboards and data pipelines.

## Why this project is used

Data Quality Engine for BigQuery

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Starlark, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, PyYAML, black, click, coloredlogs, dbt-bigquery, filelock, flake8, flakehell, google-api-core, google-api-python-client, google-cloud, google-cloud-bigquery, google-cloud-core, google-cloud-logging, google-cloud-storage, isort, jinja2, markupsafe, mashumaro, pyrate-limiter, pytest, pytest-cov, pytest-xdist, pytz, pyupgrade, pyyaml, requests-oauth2, setuptools, sqlite-utils
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: clouddq/__main__.py, clouddq/main.py, clouddq/__init__.py, clouddq/classes/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/cloud-data-quality/blob/main/README.md
- README SHA: 70caf7869da65141f5f437843d3619754a5fb109
- Manifests: Makefile, pyproject.toml, requirements.txt
- Sampled source files: clouddq/__main__.py, clouddq/main.py, clouddq/__init__.py, clouddq/classes/__init__.py
- Git tree state: captured
- Evidence fingerprint: dc3bb89139dee461837ed932085f500559de07cd33a8e3e524ffeb0cd7ddc4d9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
