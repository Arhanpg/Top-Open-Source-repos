# amazon-science/factual-confidence-of-llms

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/factual-confidence-of-llms
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T19:28:09+00:00

## Project purpose

This repository contains the code used for experiments from: Factual Confidence of LLMs: on Reliability and Robustness of Current Estimators.

## Why this project is used

Code for paper "Factual Confidence of LLMs: on Reliability and Robustness of Current Estimators"

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, bitsandbytes, boto3, datasets, deepspeed, numpy, openai, pandas, peft, protobuf, scikit-learn, seaborn, sentencepiece, spacy, torch, torcheval, transformers, typer, word2num, word2number
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/self_knowledge/main.py, main.py, src/self_knowledge/__init__.py, src/self_knowledge/arch.py

## Setup and usage

- Installation: The project uses poetry for dependency management and packaging. The latest version and instructions can be
- Installation: found on https://python-poetry.org.
- Installation: curl -sSL https://install.python-poetry.org | python3 -
- Installation: >Using poetry takes care of all dependencies, and therefore removes the need for requirements.txt. Should you still need that file for any reason, it can be generated using:
- Installation: poetry export -f requirements.txt --output requirements.txt --without-hashes

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/factual-confidence-of-llms/blob/main/README.md
- README SHA: 3ddb8082bdf6c9eff3c860eaea1a699226c671a3
- Manifests: pyproject.toml, requirements.txt
- Sampled source files: src/self_knowledge/main.py, main.py, src/self_knowledge/arch.py
- Git tree state: captured
- Evidence fingerprint: 2bf34826b319e02b16b92cad2915bb2b5459bb831e59bd905bd35aedb79e14d4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
