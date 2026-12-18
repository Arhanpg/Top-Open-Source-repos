# amazon-science/dlwp-benchmark

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/dlwp-benchmark
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:51:33+00:00

## Project purpose

A benchmark to compare different deep learning models and their backbones on synthetic Navier-Stokes and real-world data from WeatherBench, published in the ICLR 2024 AI4DiffEq Workshop and in the NeurIPS 2024 Datasets and Benchmarks track:

## Why this project is used

Code for the paper: Comparing and Contrasting Deep Learning Weather Prediction Backbones on Navier-Stokes and Atmospheric Dynamics

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/dlwpbench/__init__.py, src/dlwpbench/data/datasets/__init__.py, src/dlwpbench/data/datasets/datasets.py, src/dlwpbench/data/datasets/datasets_candidates.py

## Setup and usage

- Getting Started: To install the package, first create an environment, cd into it, and install the DLWPBench package via
- Getting Started: conda create -n dlwpbench python=3.11 -y && conda activate dlwpbench
- Getting Started: In the pip Neuraloperator package, the tucker decomposition for TFNO is not installed, so manually install the package from the source repository with
- Getting Started: git clone https://github.com/NeuralOperator/neuraloperator
- Getting Started: git checkout 05c01c3 # (optional) use the repository state that is compatible with checkpoints from our work
- Getting Started: pip install -r requirements.txt
- Getting Started: Moreover, install the torch-harmonics package for Spherical Fourier Neural Operators from the source repository with the following commands
- Getting Started: git clone https://github.com/NVIDIA/torch-harmonics.git

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/dlwp-benchmark/blob/main/README.md
- README SHA: 06164ab7eee0e9be9552d6a43f3730349d95df9e
- Manifests: pyproject.toml
- Sampled source files: src/dlwpbench/__init__.py, src/dlwpbench/data/datasets/__init__.py, src/dlwpbench/data/datasets/datasets.py, src/dlwpbench/data/datasets/datasets_candidates.py
- Git tree state: captured
- Evidence fingerprint: ea17c7dcfad9203cc0386027d5612497b9f802c9b09ac2c63a8a76236739b3b7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
