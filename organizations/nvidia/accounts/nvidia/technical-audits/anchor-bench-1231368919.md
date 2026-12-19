# NVIDIA/anchor-bench

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/anchor-bench
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:24:06+00:00

## Project purpose

Anchor Bench is an early-stage, configuration-driven toolkit for robot actuator workflows. It validates a YAML task, runs the corresponding implementation, and writes reproducible artifacts to a dedicated output directory.

## Why this project is used

DevTech - Physical AI: system identification and neural actuator model tuning library for Newton

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: GitPython, PyYAML, cmaes, filelock, huggingface-hub, mlflow, newton, numpy, optuna, pandas, protobuf, pyarrow, pydantic, sqlparse, torch, typing-extensions, usd-core
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: anchor_bench/__main__.py, anchor_bench/cli.py, anchor_bench/core/__init__.py, anchor_bench/core/artifacts.py

## Setup and usage

- Quick start: Anchor Bench requires Python 3.10 or newer and uses
- Quick start: uv for its environment and dependencies:
- Quick start: Run the included trajectory example:
- Quick start: uv run anchor-bench \
- Quick start: --config examples/trajectory/so101_motion_pack.yaml \
- Quick start: --output outputs/so101_motion_pack
- Quick start: The command validates the configuration and writes config.yaml,
- Quick start: trajectories.parquet, and a .completed marker under the selected output

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/anchor-bench/blob/main/README.md
- README SHA: 85cc2ec31af926d06a8a56dc36cc19feba50f3d6
- Manifests: pyproject.toml
- Sampled source files: anchor_bench/__main__.py, anchor_bench/cli.py, anchor_bench/core/__init__.py, anchor_bench/core/artifacts.py
- Git tree state: captured
- Evidence fingerprint: 5804c71b417b8bec6ad9f32806196181ab3ad400802df80c83914c94915b17be

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
