# NVIDIA/Nemotron-CORTEXA

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Nemotron-CORTEXA
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:14:35+00:00

## Project purpose

This is the official codebase for the ICML 2025 paper: Nemotron-CORTEXA: Enhancing LLM Agents for Software Engineering Tasks via Improved Localization and Solution Diversity. Please see this blogpost for a high-level overview.

## Why this project is used

Nemotron-CORTEXA is an open-source software engineering agent that fixes GitHub issues.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: datasets, docker, filelock, jsonschema, langchain-community, networkx, openai, paramiko, python-lsp-jsonrpc, python-lsp-server, scikit-learn, scipy, sentence-transformers, swebench, tiktoken, torch, transformers, tree_sitter, tree_sitter_python, unidiff
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/cortexa/__init__.py, src/cortexa/evaluate/__init__.py, src/cortexa/evaluate/eval_instance.py, src/cortexa/evaluate/eval_util.py

## Setup and usage

- Installation: Download the repo and install the repo with

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Nemotron-CORTEXA/blob/main/README.md
- README SHA: 13fb7307d6b4506ccc2a8a4a82a998918cc69cb2
- Manifests: pyproject.toml, docker/Dockerfile, docker/requirements.txt
- Sampled source files: src/cortexa/evaluate/eval_instance.py, src/cortexa/evaluate/eval_util.py
- Git tree state: captured
- Evidence fingerprint: 9a7524e89c39781e165df7c2310f9b30a6a7914a616ac586abf421b82148c25e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
