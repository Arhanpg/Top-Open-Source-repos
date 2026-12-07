# PaddlePaddle/flash-attention

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/flash-attention
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T16:07:00+00:00

## Project purpose

This repository provides the official implementation of FlashAttention and FlashAttention-2 from the following papers.

## Why this project is used

Fast and memory-efficient exact attention

## Core features

- CUDA 11.4 and above.: CUDA 11.4 and above.
  - Evidence: README.md#Installation and features
- PyTorch 1.12 and above.: PyTorch 1.12 and above.
  - Evidence: README.md#Installation and features
- Make sure that PyTorch is installed.: Make sure that PyTorch is installed.
  - Evidence: README.md#Installation and features
- Make sure that packaging is installed (pip install packaging): Make sure that packaging is installed (pip install packaging)
  - Evidence: README.md#Installation and features
- Make sure that ninja is installed and that it works correctly (e.g. ninja: Make sure that ninja is installed and that it works correctly (e.g. ninja
  - Evidence: README.md#Installation and features
- Ampere, Ada, or Hopper GPUs (e.g., A100, RTX 3090, RTX 4090, H100). Support for Turing: Ampere, Ada, or Hopper GPUs (e.g., A100, RTX 3090, RTX 4090, H100). Support for Turing
  - Evidence: README.md#Installation and features
- Datatype fp16 and bf16 (bf16 requires Ampere, Ada, or Hopper GPUs).: Datatype fp16 and bf16 (bf16 requires Ampere, Ada, or Hopper GPUs).
  - Evidence: README.md#Installation and features
- All head dimensions up to 256. Head dim > 192 backward requires A100/A800 or H100/H800.: All head dimensions up to 256. Head dim > 192 backward requires A100/A800 or H100/H800.
  - Evidence: README.md#Installation and features

## Technology stack

- Languages: Python, C++, Cuda, CMake, C, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: csrc/flash_attn/src/block_info.h, csrc/flash_attn/src/calc_reduced_attn_scores_dispatch/launch_template.h, csrc/flash_attn/src/calc_reduced_attn_scores_kernel.h, csrc/flash_attn/src/cuda_utils.h

## Setup and usage

- Usage: We've been very happy to see FlashAttention being widely adopted in such a short
- Usage: time after its release. This page
- Usage: contains a partial list of places where FlashAttention is being used.
- Usage: FlashAttention and FlashAttention-2 are free to use and modify (see LICENSE).
- Usage: Please cite and credit FlashAttention if you use it.
- Installation and features: - CUDA 11.4 and above.
- Installation and features: - PyTorch 1.12 and above.
- Installation and features: container from Nvidia, which has all the required tools to install FlashAttention.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/PaddlePaddle/flash-attention/blob/main/README.md
- README SHA: 79d33453003b1dcebd494b973d1f53a87169e39a
- Manifests: Makefile, setup.py, csrc/CMakeLists.txt, flashmask/setup.py, training/Dockerfile, csrc/ft_attention/setup.py
- Sampled source files: csrc/flash_attn/src/block_info.h, csrc/flash_attn/src/calc_reduced_attn_scores_dispatch/launch_template.h, csrc/flash_attn/src/calc_reduced_attn_scores_kernel.h, csrc/flash_attn/src/cuda_utils.h
- Git tree state: captured
- Evidence fingerprint: a02b344323c939bfdbbc33ff4ab4261204aeeb4566938d78c372c208d1351c94

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
