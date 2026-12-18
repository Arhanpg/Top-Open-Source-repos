# SAP-samples/operational-turing-test

- Company: SAP
- Account: SAP-samples
- Repository: https://github.com/SAP-samples/operational-turing-test
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:12:36+00:00

## Project purpose

This repository contains the code, generated data, precomputed results, and figures for the Operational Turing Test (OTT). OTT is a benchmark construction for testing whether tabular models can distinguish legal database states from single-rule violations when ordinary value statistics are intentionally matched.

## Why this project is used

The Operational Turing Test operationalizes a formal barrier for Tabular Foundation Models.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, PLpgSQL
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-ai-inference, matplotlib, numpy, openai, pandas, python-dotenv, scikit-learn, scipy, statsmodels, tabicl, tabpfn, xgboost
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/bank_pilot/__init__.py, src/bank_pilot/corruptor.py, src/bank_pilot/features.py, src/bank_pilot/generator.py

## Setup and usage

- Installation: git clone https://github.com/SAP-samples/operational-turing-test.git
- Installation: cd operational-turing-test
- Installation: python -m venv .venv && source .venv/bin/activate
- Installation: pip install -e ".[dev,tabpfn]"

## Limitations and caveats

- Known Issues: - The LLM source-artifact controls depend on hosted model deployments and may
- Known Issues: vary with provider-side model snapshots.
- Known Issues: - The RDB-PFN baseline requires a third-party implementation that is not vendored

## Evidence and provenance

- README: https://github.com/SAP-samples/operational-turing-test/blob/main/README.md
- README SHA: d6597a88b1f6c1dbba7c91e1962ea873d2216225
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/bank_pilot/corruptor.py, src/bank_pilot/features.py, src/bank_pilot/generator.py
- Git tree state: captured
- Evidence fingerprint: e96749cfb49b051b3ed024c383572c0739b0e529ca1f33b681352e339ece30d0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
