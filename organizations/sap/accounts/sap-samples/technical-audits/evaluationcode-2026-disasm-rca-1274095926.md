# SAP-samples/evaluationcode-2026-disasm-rca

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/evaluationcode-2026-disasm-rca
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:09:29+00:00

## Project purpose

This repository provides the implementation of the evaluation metrics used in our ASE 2026 paper (link will be added). The evaluation pipeline involves multiple LLM-based and text-based metrics whose implementation details are non-trivial to reproduce from the paper description alone; we provide this code to support reproducibility.

## Why this project is used

Implements LLM-based and text-based evaluation metrics for assessing automated root cause analysis of segmentation faults in SAP HANA, as described in our research paper.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: bert-score, evaluate, generative-ai-hub-sdk, pysbd, torch
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/__init__.py, src/core/__init__.py, src/core/llm.py, src/core/parser.py

## Setup and usage

- Download and Installation: git clone https://github.com/SAP-samples/evaluationcode-2026-disasm-rca.git
- Download and Installation: cd evaluationcode-2026-disasm-rca
- Download and Installation: > **Note:** This project uses SAP AI Core services via generative-ai-hub-sdk.
- Download and Installation: > Running the evaluation requires access to SAP AI Core, which is available to SAP employees only.
- Download and Installation: > The code is provided for transparency and reproducibility of the methodology described in the paper.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/SAP-samples/evaluationcode-2026-disasm-rca/blob/main/README.md
- README SHA: 77285377138a2dec8384fa13cfddd6d01a01992b
- Manifests: pyproject.toml
- Sampled source files: src/core/llm.py, src/core/parser.py
- Git tree state: captured
- Evidence fingerprint: 93f8e914cd8f0008ccea64919231596750b785172e1f6690c4b0fedf2962a8a5

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
