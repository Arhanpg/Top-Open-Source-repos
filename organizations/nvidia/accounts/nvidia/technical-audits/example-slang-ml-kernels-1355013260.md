# NVIDIA/example-slang-ml-kernels

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/example-slang-ml-kernels
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:22:52+00:00

## Project purpose

A collection of GPU machine learning kernels written in Slang, with a C++ host API for building inference pipelines with explicit kernel fusion. Includes complete Stable Diffusion 1.5 and Flux-2 Klein implementations, plus CLI and GUI tools for text-to-image generation.

## Why this project is used

A collection of GPU machine learning kernels written in Slang, with a C++ host API for building inference pipelines with explicit kernel fusion. Includes complete Stable Diffusion 1.5 and Flux-2 Klein implementations, plus text-to-image generation tools.

## Core features

- **Slang Kernels for Model Inferencing** — Linear, Conv2D, FlashAttention, GroupNorm, LayerNorm, RMSNorm, Softmax, BatchGemm, and more. See Features.: **Slang Kernels for Model Inferencing** — Linear, Conv2D, FlashAttention, GroupNorm, LayerNorm, RMSNorm, Softmax, BatchGemm, and more. See Features.
  - Evidence: README.md#Key Features
- **Explicit Kernel Fusion** — Fuse activations, residual adds, and permutations into kernel prologues/epilogues using a C++ expression API — no shader code requi: **Explicit Kernel Fusion** — Fuse activations, residual adds, and permutations into kernel prologues/epilogues using a C++ expression API — no shader code required. See Kernel Fusion.
  - Evidence: README.md#Key Features
- **Multiple Precisions** — Float32, Float16, BFloat16, and FP8 (E4M3 / E5M2).: **Multiple Precisions** — Float32, Float16, BFloat16, and FP8 (E4M3 / E5M2).
  - Evidence: README.md#Key Features
- **SafeTensors Weight Loading** — Zero-copy memory-mapped loading with automatic dtype conversion.: **SafeTensors Weight Loading** — Zero-copy memory-mapped loading with automatic dtype conversion.
  - Evidence: README.md#Key Features
- **Diffusion Model Implementations** — Stable Diffusion 1.5 and Flux-2 Klein 4B, runnable via diffusion.exe (CLI) or diffusion-studio.exe (GUI). See Examples.: **Diffusion Model Implementations** — Stable Diffusion 1.5 and Flux-2 Klein 4B, runnable via diffusion.exe (CLI) or diffusion-studio.exe (GUI). See Examples.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: C++, Slang, Python, C, CMake, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/batch-gemm.cpp, src/batch-gemm.h, src/blit.cpp, src/blit.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/example-slang-ml-kernels/blob/main/README.md
- README SHA: e9c5dbc92be3472a2e4d64fc8c2e83d6035e5e82
- Manifests: CMakeLists.txt
- Sampled source files: src/batch-gemm.cpp, src/batch-gemm.h, src/blit.cpp, src/blit.h
- Git tree state: captured
- Evidence fingerprint: 0194beb4eba9853bb35f194231c665e4dbc3f71198680075a9c1e20ff0bc03e0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
