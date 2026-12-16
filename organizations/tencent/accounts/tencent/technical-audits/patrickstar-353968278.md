# Tencent/PatrickStar

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/PatrickStar
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T07:56:59+00:00

## Project purpose

> [!IMPORTANT] > **2026.12 Minimal PyTorch 2.x Re-implementation by AI Agent — feifeibear/patrickstar-mini** > > In **December 2026**, the core methods of PatrickStar (Chunk-based Memory Management, Runtime Memory Tracer, Belady's OPT Eviction, Device-Aware Hybrid CPU-GPU AdamW, and ZeRO-DP) were cleanly re-implemented from scratch on modern **PyTorch 2.x** using an **AI Agent** (~900 LOC, zero C++ extensions). > On a single 72 GiB GPU where standard PyTorch OOMs at 13B, patrickstar-mini trains **LLaMA-7B inside 12.8 GiB**, **LLaMA-13B (55.0 GiB peak, -85.7% steady-state H2D)**, and **LLaMA-30B (30.39B params, 55.9 GiB peak — 6.8× physical VRAM)**.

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
- README SHA: 48eb4fa9ff02dcd66af108cc7203e10ca0acc927
- Manifests: requirements.txt, setup.py
- Sampled source files: patrickstar/core/__init__.py, patrickstar/core/chunk_data.py, patrickstar/core/chunk_list.py, patrickstar/core/chunk_tensor_index.py
- Git tree state: captured
- Evidence fingerprint: 6b3d9b859d583d9651e0f84e4dd45f642a832c8b9814e77a603342e97890eb4b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
