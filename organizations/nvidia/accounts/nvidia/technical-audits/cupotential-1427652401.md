# NVIDIA/cuPotential

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cuPotential
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:40:20+00:00

## Project purpose

cuPotential is a CUDA-X library for efficient computation of molecular interactions found in standard forcefields for molecular dynamics. Its OpenMM plugin provides nonbonded forces, an integrator, and a barostat backed by the cuPotential runtime.

## Why this project is used

cuPotential is a CUDA-X library for efficient computation of molecular interactions found in standard forcefields for molecular dynamics. Its OpenMM plugin provides nonbonded forces, an integrator, and a barostat backed by the cuPotential runtime.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Cuda, C, SWIG, Shell, CMake, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ci/lib/__init__.py, ci/lib/compile_timing.py, ci/lib/console.py, ci/lib/proc.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cuPotential/blob/main/README.md
- README SHA: eeecb6c509bd115cb15e200a3211569291297c3b
- Manifests: Dockerfile, plugins/openmm/CMakeLists.txt, plugins/openmm/pyproject.toml, plugins/openmm/setup.py, plugins/openmm/cpp/CMakeLists.txt, plugins/openmm/samples/Dockerfile
- Sampled source files: ci/lib/__init__.py, ci/lib/compile_timing.py, ci/lib/console.py, ci/lib/proc.py
- Git tree state: captured
- Evidence fingerprint: 503cf9e831367df85c8fc9df56147a4044e588e0f2579a4382947033433e508b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
