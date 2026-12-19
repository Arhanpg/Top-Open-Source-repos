# SAP/process-evaluation-framework

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/process-evaluation-framework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:52:45+00:00

## Project purpose

This repository provides a framework for evaluating and comparing BPMN process models using structural, behavioral, and semantic similarity metrics. Alongside a structural similarity score it reports a trace-based behavioral score and a hybrid score that combines the two.

## Why this project is used

This repository is a framework for pairwise comparsion of Business Process Model and Notations (BPMNs)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jupyter Notebook
- Frameworks/libraries: Unknown / not established
- Dependency names: ipykernel, marimo, matplotlib, nbformat, pandas, plotly, pydantic, sentence-transformers
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: model_evaluation/__init__.py, model_evaluation/_loaders.py, model_evaluation/bpmn_conversion.py, model_evaluation/bpmn_normalization.py

## Setup and usage

- Installation: The evaluation logic is packaged as an importable Python library. Install it from the repository root:
- Installation: poetry install # installs the full library (structural + trace + hybrid + normalization)
- Installation: poetry install --extras dashboard # adds the marimo dashboard + notebook deps
- Installation: pip install -e '.[dashboard]'
- Quick start: from model_evaluation import (
- Quick start: load_bpmn_xml, load_signavio_json,
- Quick start: calculate_bpmn_similarity,
- Quick start: calculate_trace_similarity, calculate_ngram_similarity,

## Limitations and caveats

- Known limitations: - **Attached (boundary) events** on BPMN activities are not currently handled by the Petri-net trace extraction; models that rely on them may not fully reflect their behavioral variants.
- Security / Disclosure: If you find any bug that may be a security problem, please follow the instructions in our security policy to report it. Please do not create GitHub issues for security-related doubts or problems.

## Evidence and provenance

- README: https://github.com/SAP/process-evaluation-framework/blob/main/README.md
- README SHA: a7e605f1dbfa59757323afd22c9fdb06c3ae4858
- Manifests: pyproject.toml
- Sampled source files: model_evaluation/__init__.py, model_evaluation/_loaders.py, model_evaluation/bpmn_conversion.py, model_evaluation/bpmn_normalization.py
- Git tree state: captured
- Evidence fingerprint: 85a54fa9c64d0fa3ca445e23425c55985f2a73bee51a717d65be11ac2b2d62b2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
