# microsoft/AttentionEngine

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AttentionEngine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T18:48:37+00:00

## Project purpose

AttentionEngine is a unified framework to customize attention, including transformer attention and linear attention. AttentionEngine provides users with pythonic interface to define customized attention **flexibly** and automatically generate device code with **high performance**. For example, user can define softmax attention with only 80 lines of code and get the optimized fused kernel automatically.

## Why this project is used

AttentionEngine is a unified framework to customize attention, including transformer attention and linear attention. AttentionEngine provides users with pythonic interface to define customized attention **flexibly** and automatically generate device code with **high performance**. For example, user can define softmax attention with only 80 lines of code and get the optimized fused kernel automatically.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Cuda, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: attention_engine/core/__init__.py, attention_engine/core/codegen/common.py, attention_engine/core/codegen/tl_gen.py, attention_engine/core/lower/lower.py

## Setup and usage

- Installation: - install cuda==12.4 & pytorch, or use the docker image[Recommended]
- Installation: pytorch/pytorch:2.6.0-cuda12.4-cudnn9-devel
- Installation: - clone the repo and its submodule
- Installation: git clone --recursive https://github.com/smallscientist1/AttentionEngine.git
- Installation: - install **TileLang**: change directory cd 3rd_parties/tilelang and build TileLang from source according to this link (https://github.com/tile-ai/tilelang/blob/main/docs/get_started/Installation.md#method-2-install-from-source-using-the-bundled-tvm-submodule)
- Installation: > We are currently migrating to newer version of TileLang. Some examples may need to install a later version of TileLang(https://github.com/smallscientist1/tilelang/tree/attnengine_upstream_new)
- Installation: - export some environment variables
- Installation: export PYTHONPATH="$(pwd)/attention_engine:$(pwd)/3rd_parties/tilelang:$PYTHONPATH"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AttentionEngine/blob/main/README.md
- README SHA: a90b94ac101d4d491b766446e34995c19cccffdc
- Manifests: none
- Sampled source files: attention_engine/core/__init__.py, attention_engine/core/codegen/common.py, attention_engine/core/codegen/tl_gen.py, attention_engine/core/lower/lower.py
- Git tree state: captured
- Evidence fingerprint: 569da260c208c61b736ca7d5f4fabb48f4d6aea26d363f3fc8efdd400af98a1e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
