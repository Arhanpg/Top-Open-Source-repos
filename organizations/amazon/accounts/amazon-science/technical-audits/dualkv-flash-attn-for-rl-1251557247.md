# amazon-science/dualkv-flash-attn-for-rl

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/dualkv-flash-attn-for-rl
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:37:29+00:00

## Project purpose

Code release for *"DualKV: Shared-Prompt Flash-Attention Kernels for Efficient Policy Updates in RL Training"*.

## Why this project is used

Implementation of DualKV: Shared-Prompt Flash Attention for Efficient RL Training with Large Rollouts and Long Contexts

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Shell, Cuda, Jupyter Notebook, Jinja, Dockerfile, C, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, codetiming, datasets, dill, fastapi, hydra-core, latex2sympy2_extended, liger-kernel, math_verify, numpy, packaging, pandas, peft, pre-commit, pyarrow, pybind11, pylatexenc, ray, tensorboard, tensordict, torchdata, transformers, uvicorn, wandb
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: verl/verl/model_merger/__main__.py, flash-attention/csrc/flash_attn/src/alibi.h, flash-attention/csrc/flash_attn/src/block_info.h, flash-attention/csrc/flash_attn/src/dropout.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/amazon-science/dualkv-flash-attn-for-rl/blob/main/README.md
- README SHA: d050702874f76e4311e53a7be71994d8a26a650a
- Manifests: flash-attention/Makefile, flash-attention/setup.py, verl/pyproject.toml, verl/requirements.txt, verl/setup.py, flash-attention/flash_attn/pyproject.toml
- Sampled source files: verl/verl/model_merger/__main__.py, flash-attention/csrc/flash_attn/src/alibi.h, flash-attention/csrc/flash_attn/src/block_info.h, flash-attention/csrc/flash_attn/src/dropout.h
- Git tree state: captured
- Evidence fingerprint: 199d9505d7424fd4b59c74886f4bd46aaa7d0b05ec8a614ecf7e7ef10a35d6a3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
