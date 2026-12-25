# amazon-science/unconditional-time-series-diffusion

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/unconditional-time-series-diffusion
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:16:17+00:00

## Project purpose

conditioned during inference to perform predictive tasks such as forecasting. Refine: Predictions of base forecasters can be improved by leveraging the implicit probability density of TSDiff. performance on real test data.

## Why this project is used

Official PyTorch implementation of TSDiff models presented in the NeurIPS 2023 paper "Predict, Refine, Synthesize: Self-Guiding Diffusion Models for Probabilistic Time Series Forecasting"

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: black, einops, gluonts, jupyter, matplotlib, numba, opt_einsum, pykeops, pytorch-lightning, rich, scikit-learn, scipy, seaborn, torch, tqdm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/uncond_ts_diff/arch/__init__.py, src/uncond_ts_diff/arch/backbones.py, src/uncond_ts_diff/arch/s4.py, src/uncond_ts_diff/configs.py

## Setup and usage

- Installation: TSDiff requires Python 3.8 or higher.
- Installation: * Create a conda environment (optional, but recommended).
- Installation: conda create --name tsdiff --yes python=3.8 && conda activate tsdiff
- Installation: * Install this package.
- Installation: pip install --editable "."
- Installation: > We have some updates in the update branch. If you're interested in testing out TSDiff or training it on a custom dataset, using the update branch maybe faster for training.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/unconditional-time-series-diffusion/blob/main/README.md
- README SHA: 12d9bcf8c8134f2952cf24a425f3bc23cd73420d
- Manifests: pyproject.toml
- Sampled source files: src/uncond_ts_diff/arch/__init__.py, src/uncond_ts_diff/arch/backbones.py, src/uncond_ts_diff/arch/s4.py, src/uncond_ts_diff/configs.py
- Git tree state: captured
- Evidence fingerprint: 2abf2c0a042ff94b5e3d885c0ba8616bad1a00532c6b140db5b3d88855041cb4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
