# Tencent/Tencent-Yuanbao-Reranker-v1.5

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/Tencent-Yuanbao-Reranker-v1.5
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T03:57:16+00:00

## Project purpose

**Joint Pruning of FFN Width, Attention Heads, and Layers**

## Why this project is used

**Joint Pruning of FFN Width, Attention Heads, and Layers**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: numpy, safetensors, torch, transformers
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/yuanbao_reranker/__init__.py, src/yuanbao_reranker/_compat.py, src/yuanbao_reranker/agree.py, src/yuanbao_reranker/data.py

## Setup and usage

- Quick Start: Python 3.10+. Install the stage you need; the package itself pulls in nothing beyond torch and
- Quick Start: python -m pip install -r requirements/inference.txt
- Quick Start: python -m pip install -e .
- Quick Start: Score a few documents:
- Quick Start: python -m yuanbao_reranker.score \
- Quick Start: --model ./models/Qwen3-Reranker-0.6B --template qwen3 \
- Quick Start: --query "what is the capital of china" \
- Quick Start: --doc "Beijing is the capital of China." \

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/Tencent-Yuanbao-Reranker-v1.5/blob/main/README.md
- README SHA: 5c8893640470090f69247ccbbf3c71647cabbc7e
- Manifests: pyproject.toml
- Sampled source files: src/yuanbao_reranker/__init__.py, src/yuanbao_reranker/_compat.py, src/yuanbao_reranker/agree.py, src/yuanbao_reranker/data.py
- Git tree state: captured
- Evidence fingerprint: 9e07ccd86a93bba98aef046b21c112c76550581ebdc144527f6acb26ec2a6ab2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
