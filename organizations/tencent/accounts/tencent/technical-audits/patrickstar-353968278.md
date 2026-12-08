# Tencent/PatrickStar

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/PatrickStar
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T08:00:47+00:00

## Project purpose

See CHANGE_LOG.md.

## Why this project is used

PatrickStar enables Larger, Faster, Greener Pretrained Models for NLP and democratizes AI for everyone.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++
- Frameworks/libraries: Unknown / not established
- Dependency names: ninja, psutil, pytest, rich, scipy, torch, transformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: patrickstar/core/__init__.py, patrickstar/core/chunk_data.py, patrickstar/core/chunk_list.py, patrickstar/core/chunk_tensor_index.py

## Setup and usage

- Installation: Note that PatrickStar requires gcc of version 7 or higher. You could also use NVIDIA NGC images, the following image is tested:
- Installation: docker pull nvcr.io/nvidia/pytorch:21.06-py3
- Usage: PatrickStar is based on PyTorch, making it easy to migrate a pytorch project. Here is an example of PatrickStar:
- Usage: from patrickstar.runtime import initialize_engine
- Usage: "betas": (0.9, 0.999),
- Usage: "use_hybrid_adam": True,
- Usage: "fp16": { # loss scaler params
- Usage: "initial_scale_power": 2 ** 3,

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/PatrickStar/blob/master/README.md
- README SHA: b789fc288e7888fe238e79a0bd9e1646445af09b
- Manifests: requirements.txt, setup.py
- Sampled source files: patrickstar/core/__init__.py, patrickstar/core/chunk_data.py, patrickstar/core/chunk_list.py, patrickstar/core/chunk_tensor_index.py
- Git tree state: captured
- Evidence fingerprint: b047d7f09a407579873cb357a3115e6b7d45ce3bcaa8fdf7529730b403666065

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
