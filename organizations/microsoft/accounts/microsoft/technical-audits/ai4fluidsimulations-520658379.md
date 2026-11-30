# microsoft/AI4FluidSimulations

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AI4FluidSimulations
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T15:57:27+00:00

## Project purpose

**AI for Industry Simulations** is a project for training large-scale surrogate models for solving partial differential equations (PDEs) with deep learning. We target large-scale three-dimensional applications as common in industrial applications such as reservoir simulation. The current repository contains two example applications:

## Why this project is used

Train large-scale surrogate models for CO2 flow in porous media or for solving the 3D Navier Stokes Equation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Assembly, Python, Julia, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: simulation/setup_simulation.sh, simulation/sleipner/create_grid.py, simulation/sleipner/gen_model_sleipner.py, training/example_pfno.py

## Setup and usage

- Quickstart for parallel FNO training: Clone this repository:
- Quickstart for parallel FNO training: git clone https://github.com/microsoft/AI4FluidSimulations
- Quickstart for parallel FNO training: Go to the training directory and pull our docker image for training:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AI4FluidSimulations/blob/main/README.md
- README SHA: 6d170b0920ce3c62fa700fb49c50b9e7b5a3625c
- Manifests: none
- Sampled source files: simulation/setup_simulation.sh, simulation/sleipner/create_grid.py, simulation/sleipner/gen_model_sleipner.py, training/example_pfno.py
- Git tree state: captured
- Evidence fingerprint: 1a7f316db1cc3634b4c12b183aaf146af03bfa3fd76bbe3f2342ac0d03230b84

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
