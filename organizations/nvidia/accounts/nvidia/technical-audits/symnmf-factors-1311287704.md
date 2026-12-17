# NVIDIA/SymNMF-factors

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/SymNMF-factors
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:24:01+00:00

## Project purpose

GPU-accelerated symmetric non-negative matrix factorization for discovering latent factors in large similarity and dependence matrices. The AdaptGrow solver and the synthetic correlation / TPDM generators follow Ghita et al. (2026).

## Why this project is used

SymNMF-factors is a GPU-accelerated implementation of symmetric non-negative matrix factorization for large similarity and dependence matrices.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: numpy, scipy, torch
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: adaptgrow/__init__.py, adaptgrow/_core.py, adaptgrow/adagrad.py, adaptgrow/adaptgrow.py

## Setup and usage

- Getting Started: Clone the repository and install it into a Python environment:
- Getting Started: git clone https://github.com/NVIDIA/SymNMF-factors.git
- Getting Started: python -m pip install -e ".[dev]"
- Getting Started: Verify the installation:
- Getting Started: from adaptgrow import AdaptGrow
- Getting Started: from adaptgrow.corr_construction import corr_construct
- Getting Started: matrix, _, _ = corr_construct(p=100, random_state=42)
- Getting Started: matrix = torch.as_tensor(matrix, dtype=torch.float32)

## Limitations and caveats

- Security: Do not report vulnerabilities through public issues. Follow
- Security: SECURITY.md to contact NVIDIA Product Security.

## Evidence and provenance

- README: https://github.com/NVIDIA/SymNMF-factors/blob/main/README.md
- README SHA: 02277cb081b3b4fa63c7e615e60ac6bdbec2b2e8
- Manifests: pyproject.toml
- Sampled source files: adaptgrow/__init__.py, adaptgrow/_core.py, adaptgrow/adagrad.py, adaptgrow/adaptgrow.py
- Git tree state: captured
- Evidence fingerprint: 3ebd50f2d917456607ac3398002846d379d5de55b7232da94e9c635d80fc295a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
