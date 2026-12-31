# GoogleCloudPlatform/document-analytics-on-bigquery

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/document-analytics-on-bigquery
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:25:11+00:00

## Project purpose

This solution provides a comprehensive, agentic framework for analyzing healthcare documents—specifically Clinical Study Summary Reports (CSSR) and Patient Profiles—using a "Zero-Copy RAG" architecture on Google Cloud. It leverages BigQuery as the central data and AI orchestration engine, integrating Document AI, Vertex AI (Gemini), and BigQuery Graph to transform unstructured PDF reports into a structured, searchable, and relational Knowledge Graph.

## Why this project is used

A deployable Intelligent Clinical Trial Platform showcasing unified healthcare document analytics within BigQuery. It uses Document AI, Gemini, and embeddings to unify unstructured clinical data (PDFs/TXTs) for graph traversal and scalable semantic search.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell, CSS, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: db-dtypes, google-cloud-bigquery, google-cloud-storage, pandas, pdf2image, plotly, pyyaml, streamlit
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: frontend/app.py, quick-install.sh, scripts/orchestrate_ingestion.py, scripts/parameterize.py

## Setup and usage

- Quick Start: [](https://console.cloud.google.com/bigquery?cloudshell=true&cloudshell_git_repo=https://github.com/GoogleCloudPlatform/document-analytics-on-bigquery&cloudshell_tutorial=tutorial.md)
- Quick Start: See INSTALLATION.md for step-by-step deployment instructions, or run ./quick-install.sh.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/document-analytics-on-bigquery/blob/main/README.md
- README SHA: 53050a6b0920e8ce7a89ed959457304dc3b29ee1
- Manifests: frontend/Dockerfile, frontend/requirements.txt
- Sampled source files: frontend/app.py, quick-install.sh, scripts/orchestrate_ingestion.py, scripts/parameterize.py
- Git tree state: captured
- Evidence fingerprint: 272a9a5bc48fcb478e3d73a65d76f9174d3d29329a4543a83cac51002b45701d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
