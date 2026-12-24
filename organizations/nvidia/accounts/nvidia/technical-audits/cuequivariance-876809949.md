# NVIDIA/cuEquivariance

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cuEquivariance
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:35:01+00:00

## Project purpose

cuEquivariance is an NVIDIA Python library designed to facilitate the construction of high-performance geometric neural networks using segmented polynomials and triangular operations. cuEquivariance provides a comprehensive API for describing segmented polynomials made out of segmented tensor products and optimized CUDA kernels for their execution. Additionally, cuEquivariance offers bindings for both PyTorch and JAX, ensuring broad compatibility and ease of integration.

## Why this project is used

cuEquivariance is a math library that is a collective of low-level primitives and tensor ops to accelerate widely-used models, like DiffDock, MACE, Allegro and NEQUIP, based on equivariant neural networks. Also includes kernels for accelerated structure prediction.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Standard ML, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: autodocsumm, cuequivariance, cuequivariance-jax, cuequivariance-torch, e3nn, einops, flax, graphviz, ipykernel, jax, jupyter-sphinx, matplotlib, myst-parser, networkx, numpy, nvidia-sphinx-theme, opt_einsum, packaging, scipy, sphinx, sphinx-design, sympy, torch
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cuequivariance/cuequivariance/__main__.py, cuequivariance_jax/cuequivariance_jax/__main__.py, cuequivariance_torch/cuequivariance_torch/__main__.py, .github/evals/cueq_challenges.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cuEquivariance/blob/main/README.md
- README SHA: 63d17ad1abb7753fdeb4df570bd07ce940a25363
- Manifests: cuequivariance/pyproject.toml, cuequivariance_jax/pyproject.toml, cuequivariance_torch/pyproject.toml, docs/requirements.txt, skills/cuequivariance-jax/scripts/requirements.txt, skills/cuequivariance-torch/scripts/requirements.txt
- Sampled source files: cuequivariance/cuequivariance/__main__.py, cuequivariance_jax/cuequivariance_jax/__main__.py, cuequivariance_torch/cuequivariance_torch/__main__.py, .github/evals/cueq_challenges.py
- Git tree state: captured
- Evidence fingerprint: 2fbeaa1af1961d468cd62a1a3d0bc05f4b69ec76ee9a6fff0de5966458b176a1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
