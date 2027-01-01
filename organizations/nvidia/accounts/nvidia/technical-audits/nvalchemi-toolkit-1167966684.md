# NVIDIA/nvalchemi-toolkit

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvalchemi-toolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:16:59+00:00

## Project purpose

NVIDIA ALCHEMI Toolkit is a GPU-first Python framework for AI atomic simulations. Run batched molecular dynamics (MD) and relaxation, train or fine-tune machine-learned interatomic potentials (MLIPs), and scale the same composable workflows from one GPU to multi-GPU systems.

## Why this project is used

ALCHEMI Toolkit is a developer toolkit for accelerating training and inference for AI in chemistry and material science.

## Core features

- **Batched GPU simulation**: run many MD or geometry relaxation jobs in one: **Batched GPU simulation**: run many MD or geometry relaxation jobs in one
  - Evidence: README.md#Key Features
- **Bring your own model**: use MACE, AIMNet2 or UMA, or wrap another MLIP with: **Bring your own model**: use MACE, AIMNet2 or UMA, or wrap another MLIP with
  - Evidence: README.md#Key Features
- **Training, fine-tuning and distillation**: combine energy, force and stress objectives: **Training, fine-tuning and distillation**: combine energy, force and stress objectives
  - Evidence: README.md#Key Features
- **Generative workflows**: use a model-agnostic API for batched structure: **Generative workflows**: use a model-agnostic API for batched structure
  - Evidence: README.md#Key Features
- **Molecular crystal structure prediction (CSP) primitives**: generate random: **Molecular crystal structure prediction (CSP) primitives**: generate random
  - Evidence: README.md#Key Features
- **Energy landscape exploration**: find minimum-energy paths with batched: **Energy landscape exploration**: find minimum-energy paths with batched
  - Evidence: README.md#Key Features
- **Multi-GPU scaling**: split one large atomic system across GPUs with spatial: **Multi-GPU scaling**: split one large atomic system across GPUs with spatial
  - Evidence: README.md#Key Features
- **Data at scale**: use GPU-resident AtomicData and Batch, Zarr storage,: **Data at scale**: use GPU-resident AtomicData and Batch, Zarr storage,
  - Evidence: README.md#Key Features
- **Composable dynamics and hooks**: create custom integrators, chain simulation: **Composable dynamics and hooks**: create custom integrators, chain simulation
  - Evidence: README.md#Key Features
- **Agent-ready guidance**: an agent skill and AGENTS.md teach coding: **Agent-ready guidance**: an agent skill and AGENTS.md teach coding
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Standard ML, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: click, jaxtyping, loguru, numpy, nvalchemi-toolkit-ops, nvidia-physicsnemo, periodictable, plotext, plum-dispatch, pydantic, rich, tensordict, torch, zarr
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nvalchemi/training/cli.py, .licenses/generate_licenses.sh, .licenses/inventory.py, .licenses/test_inventory.py

## Setup and usage

- Installation: Create a virtual environment with uv venv, then choose an install command
- Installation: for your CUDA version.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvalchemi-toolkit/blob/main/README.md
- README SHA: 38d117dc7a464388459938ed1ef5cad2d0a059e4
- Manifests: Makefile, pyproject.toml, docs/Makefile
- Sampled source files: nvalchemi/training/cli.py, .licenses/generate_licenses.sh, .licenses/inventory.py, .licenses/test_inventory.py
- Git tree state: captured
- Evidence fingerprint: ff6ee982ac0e62d88920c8920bafbafcedfc31533df107666298ee9de6be4885

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
