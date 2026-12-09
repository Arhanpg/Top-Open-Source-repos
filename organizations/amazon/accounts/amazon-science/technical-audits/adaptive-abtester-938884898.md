# amazon-science/adaptive-abtester

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/adaptive-abtester
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:20:23+00:00

## Project purpose

This project implements methods from the paper [Stronger Neyman Regret Guarantees for Adaptive Experimental Design](https://arxiv.org/abs/2502.17427). It is built to test and compare adaptive A/B testing techniques. We compare our adaptive, strongly convex, no-variance-regret average treatment effect (ATE) estimation algorithms with the adaptive no-variance-regret algorithm from Dai et al (2023).

## Why this project is used

Implementation of an adaptive experimental design algorithm

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: spacy
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: abtester/__init__.py, abtester/optimizers.py, scripts/dataset_download.sh, scripts/helper.py

## Setup and usage

- Usage: python scripts/preprocess.py
- Usage: python -m scripts.run_experiments

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/adaptive-abtester/blob/main/README.md
- README SHA: d494ddf8d05bde956fcdc0d75d827d83c7e3f609
- Manifests: pyproject.toml
- Sampled source files: abtester/__init__.py, abtester/optimizers.py, scripts/dataset_download.sh, scripts/helper.py
- Git tree state: captured
- Evidence fingerprint: 838f3049b6f790e7594e85fec8ac2d7f1d5e52c9debe67f67823f510abdcac01

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
