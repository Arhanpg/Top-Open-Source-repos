# NVIDIA/torch-harmonics

- Company: NVIDIA
- GitHub account: [https://github.com/NVIDIA](https://github.com/NVIDIA)
- Mapping status: verified
- Repository: [NVIDIA/torch-harmonics](https://github.com/NVIDIA/torch-harmonics)
- Default branch: main
- README: [Open upstream README](https://github.com/NVIDIA/torch-harmonics/blob/main/README.md)
- README blob SHA: 130e00d8495f135224c9977f41741e8450a82c1f
- README bytes captured: 33562
- README truncated at capture limit: False
- Repository ID: 587447959
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Differentiable signal processing on the sphere for PyTorch

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T19:41:16+00:00

### Short excerpt (up to 300 words)

> SPDX-FileCopyrightText: Copyright (c) 2022 torch-harmonics requires Python 3.11

### README headings

- torch-harmonics
- Overview
- Installation
- Prebuilt wheels
- PyPI
- Building from source
- Docker
- Getting started
- a band-limited field: synthesize it from random coefficients
- analysis recovers the coefficients: to about 1e-6 in float32, or 1e-3 on GPUs that run
- float32 matmuls in TF32, as NVIDIA's PyTorch containers do by default
- a learnable DISCO convolution on the same grid
- Grids
- Distributed
- Training
- Tutorials
- Background
- Spherical harmonics
- Spherical harmonic transform
- Discrete Legendre transform
- Discrete-continuous convolutions on the sphere
- Spherical (neighborhood) attention
- Benchmarks
- run full suite on current GPU
- filter by name or tag
- save a baseline, then compare after a change
- Examples and reproducibility
- Remarks on automatic mixed precision (AMP) support
- Contributors
- Cite us

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> SPDX-FileCopyrightText: Copyright (c) 2022

### Getting started and usage: Installation

> torch-harmonics requires Python 3.11

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Jupyter Notebook | 45,176,740 |
| Python | 3,206,381 |
| Cuda | 976,629 |
| C++ | 241,278 |
| C | 7,377 |
| Shell | 2,652 |
| Dockerfile | 2,609 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: black, coverage, h5py, healpy, myst-nb, numpy, nvidia-sphinx-theme, parameterized, pillow, pre-commit, pytest, pytest-cov, requests, ruff, scipy, sphinx, sphinx-copybutton, sphinxcontrib-bibtex, torch, tqdm
- setup.py (capture: captured)
- docs/Makefile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: BSD-3-Clause
- Stars at capture: 735
- Forks at capture: 79
- Last updated: 2026-12-15T18:47:02Z
- Last pushed: 2026-12-16T13:33:33Z
- Topics: machine-learning, pytorch, signal-processing, sphere

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/NVIDIA/torch-harmonics)
- [README](https://github.com/NVIDIA/torch-harmonics/blob/main/README.md)
- [Issues](https://github.com/NVIDIA/torch-harmonics/issues)
- [Releases](https://github.com/NVIDIA/torch-harmonics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
