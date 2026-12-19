# NVIDIA/cdf-orchestration

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cdf-orchestration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:23:25+00:00

## Project purpose

The Cosmos Data Factory (CDF) Orchestrator is an Airflow-based workflow orchestrator that runs on Kubernetes. It packages Directed Acyclic Graphs (DAGs) and plugins into the Airflow controller image that you build and deploy, and it can deploy GPU inference services and batch tasks in the cluster. Use it to run Synthetic Data Generation (SDG) workflows that create annotated video and image data for Cosmos model training or other physical AI use cases.

## Why this project is used

Scaled workflows for PAIDF

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Standard ML, JavaScript, Shell, Makefile, CSS, Smarty, HTML, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: apache-airflow, apache-airflow-providers-cncf-kubernetes, apache-airflow-providers-fab, cryptography, multi-storage-client, ngcsdk, pillow
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: airflow/dags/__init__.py, airflow/dags/shared/__init__.py, airflow/dags/shared/models/__init__.py, airflow/dags/shared/models/manifest.py

## Setup and usage

- Getting Started: To get started with CDF Orchestration, refer to the Getting Started Guide.
- Getting Started: Refer to the docs/ directory for additional documentation.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cdf-orchestration/blob/main/README.md
- README SHA: 845b115c145fbb92768544c76e7b19a5c691058e
- Manifests: Makefile, pyproject.toml, airflow/pyproject.toml
- Sampled source files: airflow/dags/__init__.py, airflow/dags/shared/__init__.py, airflow/dags/shared/models/__init__.py, airflow/dags/shared/models/manifest.py
- Git tree state: captured
- Evidence fingerprint: bba3ab30335d2f64b248ca586d655f53fa1f9ddecd33f308e6927a435caec692

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
