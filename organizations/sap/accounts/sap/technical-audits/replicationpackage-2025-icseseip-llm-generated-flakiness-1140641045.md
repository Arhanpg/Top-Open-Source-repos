# SAP/replicationpackage-2025-icseseip-llm-generated-flakiness

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/replicationpackage-2025-icseseip-llm-generated-flakiness
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:08:58+00:00

## Project purpose

This repository contains the source code for the paper:

## Why this project is used

Replication Package for the 2025 ICSE SEIP paper "On the Flakiness of LLM-Generated Tests for Industrial and Open-Source Database Management Systems" from SAP.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Jupyter Notebook, Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: graphviz, ipywidgets, jinja2, nltk, statsmodels
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: experimental_setup/src/__init__.py, experimental_setup/src/analyze/count_tests/mysql/baseline/count_all.py, experimental_setup/src/analyze/count_tests/mysql/run_all.py, experimental_setup/src/execute/duckdb/run.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security / Disclosure: As this is a replication package, we pin dependencies on the exact version we used for our experiments.
- Security / Disclosure: These versions can and probably will have known security issues over time that we do not fix due to the nature of a replication package.
- Security / Disclosure: We recommend to execute the replication package only in a secured environment, such as a virtual system that has limited access to the outside world.
- Security / Disclosure: If you find any other bug that may be a security problem, please follow our instructions at in our security policy on how to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/replicationpackage-2025-icseseip-llm-generated-flakiness/blob/main/README.md
- README SHA: 6c50f3e177c864b55c5e95891e16e462afcf6d1c
- Manifests: experimental_setup/pyproject.toml, experimental_setup/result_db/Dockerfile
- Sampled source files: experimental_setup/src/analyze/count_tests/mysql/baseline/count_all.py, experimental_setup/src/analyze/count_tests/mysql/run_all.py, experimental_setup/src/execute/duckdb/run.py
- Git tree state: captured
- Evidence fingerprint: a0d98637fff974c4ca16dd72a1c82042bcafe20aa7d12d092e438b51b616bf36

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
