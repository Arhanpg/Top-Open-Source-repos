# amazon-science/RAGChecker

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/RAGChecker
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:23:02+00:00

## Project purpose

RAGChecker is an advanced automatic evaluation framework designed to assess and diagnose Retrieval-Augmented Generation (RAG) systems. It provides a comprehensive suite of metrics and tools for in-depth analysis of RAG performance.

## Why this project is used

RAGChecker: A Fine-grained Framework For Diagnosing RAG

## Core features

- **Holistic Evaluation**: RAGChecker offers Overall Metrics for an assessment of the entire RAG pipeline.: **Holistic Evaluation**: RAGChecker offers Overall Metrics for an assessment of the entire RAG pipeline.
  - Evidence: README.md#🌟 Highlighted Features
- **Diagnostic Metrics**: Diagnostic Retriever Metrics for analyzing the retrieval component. Diagnostic Generator Metrics for evaluating the generation component: **Diagnostic Metrics**: Diagnostic Retriever Metrics for analyzing the retrieval component. Diagnostic Generator Metrics for evaluating the generation component. These metrics provide valuable insights for targeted improvements.
  - Evidence: README.md#🌟 Highlighted Features
- **Fine-grained Evaluation**: Utilizes claim-level entailment operations for fine-grained evaluation.: **Fine-grained Evaluation**: Utilizes claim-level entailment operations for fine-grained evaluation.
  - Evidence: README.md#🌟 Highlighted Features
- **Benchmark Dataset**: A comprehensive RAG benchmark dataset with 4k questions covering 10 domains (upcoming).: **Benchmark Dataset**: A comprehensive RAG benchmark dataset with 4k questions covering 10 domains (upcoming).
  - Evidence: README.md#🌟 Highlighted Features
- **Meta-Evaluation**: A human-annotated preference dataset for evaluating the correlations of RAGChecker's results with human judgments.: **Meta-Evaluation**: A human-annotated preference dataset for evaluating the correlations of RAGChecker's results with human judgments.
  - Evidence: README.md#🌟 Highlighted Features

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: dataclasses-json, loguru, refchecker
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ragchecker/cli.py, data/benchmark/data_process.sh, data/benchmark/process_bioasq.py, data/benchmark/process_clapnq.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/RAGChecker/blob/main/README.md
- README SHA: 5acf67b25022a51f218342a53fc1c993f4701f3e
- Manifests: pyproject.toml
- Sampled source files: ragchecker/cli.py, data/benchmark/data_process.sh, data/benchmark/process_bioasq.py, data/benchmark/process_clapnq.py
- Git tree state: captured
- Evidence fingerprint: 380eea72a57bd379c29a6a216aea594581b2c288089e32927516afdc1e293d0c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
