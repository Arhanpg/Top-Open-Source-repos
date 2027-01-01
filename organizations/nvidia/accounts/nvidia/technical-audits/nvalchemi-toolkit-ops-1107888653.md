# NVIDIA/nvalchemi-toolkit-ops

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvalchemi-toolkit-ops
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:18:11+00:00

## Project purpose

NVIDIA ALCHEMI Toolkit-Ops is a collection of **GPU-optimized**, **batched** primitives for accelerating atomistic simulations. High performance compute kernels are written in NVIDIA warp-lang.

## Why this project is used

ALCHEMI Toolkit-Ops is a collection of optimized batch kernels to accelerate computational chemistry and material science workflows.

## Core features

- **Neighbor lists**: **Neighbor lists**
  - Evidence: README.md#Key Features
- Naive, cell-list, and tiled cluster-pair methods: Naive, cell-list, and tiled cluster-pair methods
  - Evidence: README.md#Key Features
- Matrix and COO formats: Matrix and COO formats
  - Evidence: README.md#Key Features
- Automatic method selection and custom pair functions: Automatic method selection and custom pair functions
  - Evidence: README.md#Key Features
- **Molecular dynamics**: **Molecular dynamics**
  - Evidence: README.md#Key Features
- NVE, NVT, NPT, and NPH ensembles: NVE, NVT, NPT, and NPH ensembles
  - Evidence: README.md#Key Features
- Langevin, Nosé-Hoover Chain, CSVR, and velocity-rescaling thermostats: Langevin, Nosé-Hoover Chain, CSVR, and velocity-rescaling thermostats
  - Evidence: README.md#Key Features
- **Geometry optimization with FIRE2 and L-BFGS**, supporting coordinate and: **Geometry optimization with FIRE2 and L-BFGS**, supporting coordinate and
  - Evidence: README.md#Key Features
- **Interatomic interactions**: **Interatomic interactions**
  - Evidence: README.md#Key Features
- Standard and periodic Fourier DFT-D3(BJ) dispersion: Standard and periodic Fourier DFT-D3(BJ) dispersion
  - Evidence: README.md#Key Features
- DSF, Ewald, and PME electrostatics: DSF, Ewald, and PME electrostatics
  - Evidence: README.md#Key Features
- Ewald and PME for charges and multipoles (Warp/PyTorch): Ewald and PME for charges and multipoles (Warp/PyTorch)
  - Evidence: README.md#Key Features
- **Differentiable electrostatics for PyTorch training**, with automatic: **Differentiable electrostatics for PyTorch training**, with automatic
  - Evidence: README.md#Key Features
- **Core kernels written in warp-lang** with PyTorch and JAX bindings: **Core kernels written in warp-lang** with PyTorch and JAX bindings
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: numpy, warp-lang
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/prune-caches.sh, benchmarks/__init__.py, benchmarks/benchmark_suite.py, benchmarks/config.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvalchemi-toolkit-ops/blob/main/README.md
- README SHA: 1f289e8e13a63220823faba8376e8069d865d0ff
- Manifests: Makefile, pyproject.toml, docs/Makefile
- Sampled source files: .github/scripts/prune-caches.sh, benchmarks/__init__.py, benchmarks/benchmark_suite.py, benchmarks/config.py
- Git tree state: captured
- Evidence fingerprint: a98e7a32dee544f6dca752bf29094c9d6b96291ba1e56ea02a3ef5702000aa58

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
