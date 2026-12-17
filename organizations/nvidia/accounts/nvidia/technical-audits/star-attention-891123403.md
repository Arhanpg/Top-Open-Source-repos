# NVIDIA/Star-Attention

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Star-Attention
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:18:25+00:00

## Project purpose

This repository contains code for the paper Star Attention: Efficient LLM Inference over Long Sequences. Star Attention is a novel block-sparse attention mechanism designed to enable efficient inference on long sequences in transformer-based LLMs. The method operates in two phases: 1. **Phase 1 - Context Encoding**: The context tokens are processed using blockwise-local attention, with the context segmented into blocks where each block is prefixed with an anchor block. 2. **Phase 2 - Query Processing and Token Generation**: The query and response tokens attend to all prior cached tokens through sequence-global attention.

## Why this project is used

Efficient LLM Inference over Long Sequences

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: flash-attn, nltk, pyyaml, scipy, torch, torchaudio, torchvision, tqdm, transformers, wonderwords
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: babilong/__init__.py, babilong/gather_results_babilong.py, babilong/metrics.py, babilong/prepare_data.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Star-Attention/blob/main/README.md
- README SHA: e063329f3170821aa688024f7b1f3cba7a3c6678
- Manifests: requirements.txt
- Sampled source files: babilong/__init__.py, babilong/gather_results_babilong.py, babilong/metrics.py, babilong/prepare_data.py
- Git tree state: captured
- Evidence fingerprint: edf2f4c372137731c196eb154987595450366c94cc7cf16651b022ed24ba062a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
