# amazon-science/assaying-ood

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/assaying-ood
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:23:03+00:00

## Project purpose

The *Assaying Out-of-Distribution Inspector* is a library to evaluate robustness, generalization and fairness properties of neural networks. It is highly configurable with the goal of speeding up and standardizing the robustness testing process of neural networks. It includes a transfer learning classification benchmark for long-tail tasks with 40+ data sets each with multiple real out-of-distribution (OOD) test sets as well as fairness data sets. For evaluation it supports standard accuracy metrics, calibration error, adversarial attacks, demographic parity, explanation infidelity, synthetic corruptions on both in- and out-of-distribution data. For fine-tuning it supports several augmentation strategies (>10 standard transformations plus popular methods such as auto-augment, random-augment, generalized MixUp, and AugMix).

## Why this project is used

The *Assaying Out-of-Distribution Inspector* is a library to evaluate robustness, generalization and fairness properties of neural networks. It is highly configurable with the goal of speeding up and standardizing the robustness testing process of neural networks. It includes a transfer learning classification benchmark for long-tail tasks with 40+ data sets each with multiple real out-of-distribution (OOD) test sets as well as fairness data sets. For evaluation it supports standard accuracy metrics, calibration error, adversarial attacks, demographic parity, explanation infidelity, synthetic corruptions on both in- and out-of-distribution data. For fine-tuning it supports several augmentation strategies (>10 standard transformations plus popular methods such as auto-augment, random-augment, generalized MixUp, and AugMix).

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ood_inspector/__init__.py, src/ood_inspector/adaptation.py, src/ood_inspector/api/__init__.py, src/ood_inspector/api/adaptation_config.py

## Setup and usage

- General usage: All experiments are executed using Hydra. They can be either run from the
- General usage: command line (CLI) or via yaml files.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/assaying-ood/blob/main/README.md
- README SHA: 06814500f793b890a9709e971e648b0c6d1d5d75
- Manifests: pyproject.toml, docs/Makefile
- Sampled source files: src/ood_inspector/__init__.py, src/ood_inspector/adaptation.py, src/ood_inspector/api/__init__.py, src/ood_inspector/api/adaptation_config.py
- Git tree state: captured
- Evidence fingerprint: eae5d6ee865be403a48286c435243c011317206dd39377b9cfd3acc50b4f72b1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
