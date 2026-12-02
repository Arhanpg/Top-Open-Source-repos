---
repository: tile-ai/tilelang
url: https://github.com/tile-ai/tilelang
category: research-scientific-computing
subcategory: gpu-kernel-compilers
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P3 / T1 / E1 / Actively developed.
---

# tile-ai/tilelang

**GitHub:** [https://github.com/tile-ai/tilelang](https://github.com/tile-ai/tilelang)  
**Category:** research-scientific-computing / gpu-kernel-compilers  
**Source-report category:** 19. Research and Scientific Computing  
**Stars in report (2026-12-02):** 9,100  
**License in report:** Catalogued MIT (LICENSE file present; raw text not rendered in overview—verify in Batch 2)  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Pythonic tile-level domain-specific language and TVM- based compiler bridging the gap between hand-tuned CUDA/CUTLASS assembly and compiler-opaque Triton—letting kernel engineers explicitly place tiles in SRAM (T.alloc_shared) and registers (T.alloc_fragment) while a layout-inference pass automates thread mapping and bank-conflict swizzling.

## Why it is useful

Paper evaluations (arXiv:2504.17577v2) report performance matching or exceeding vendor libraries and Triton on FlashAttention, Multi-Head Latent Attention (MLA), LinearAttention, and dequantized GEMM across NVIDIA, AMD ROCm, Apple Metal, and Huawei Ascend.

## Core features

Explicit memory-hierarchy intrinsics + T.Pipelined software triple-buffering (cp.async); layout inference & XOR bank-swizzling; FP8 (E4M3/E2M1), BF16, and experimental FP4 types; multi-backend Target abstraction (cuda, hip, metal, ascend, llvm, cutedsl, webgpu); IR Lower Trace, Pass Visualizer, Pass Diff, and parallel autotuner.

## Technology stack

Python (tilelang.language), Apache TVM / TIRX compiler IR, CUDA (SM70–SM120), ROCm/HIP (gfx942), Metal 4, optional LLVM 15+ / nvidia-cutlass-dsl.

## Architecture

Python DSL frontend lowering to TVM TIRX through automated layout inference, shared-memory swizzling, and target-specific backend CodeGen registries.

## Installation and quick start

pip install tilelang (or on AMD ROCm, install PyTorch ROCm 7.0 first then pip install tilelang); inspect generated CUDA/HIP via kernel.get_kernel_source().

## Practical use cases and integration

Writing custom MLA/attention/quantized MoE kernels for PyTorch/vLLM/SGLang inference engines without dropping into raw C++ CUDA.

## Community and trend evidence

Research paper (arXiv:2504.17577v2, Microsoft Research Asia); featured in Hugging Face AtlasCloud engineering blog; monthly release cadence (v0.1.1 Feb 2025 → v0.1.15 Sep 2026).

## License and security

Open-source LICENSE file confirmed present on repo (catalogued MIT; verify raw LICENSE blob directly for enterprise legal sign-off).

## Limitations and risks

High open issue count (1.1k) reflects rapid compiler evolution; LLVM CPU, CuTe DSL, and WebGPU backends are experimental; AMD gfx950 lacks CI coverage; Metal 4 cooperative-tensor GEMM limited to M5 hardware; Python 3.8 dropped.

## Engineering value score

9.23 / 10 (Usefulness: 9.3 | Popularity: P3 (C:8.6) | Trend: T1 (A:9.8) — U:9.3 P:8.8 I:9.8 Q:9.2 D:9.0 C:8.6 A:9.8 N:9.6 G:9.0 R:9.8).

## Evidence and audit status

Directly browsed GitHub repo, discussions, arXiv paper, DeepWiki IR reference, and Hugging Face kernel tutorial (github.com/tile-ai/tilelang, arxiv.org/html/2504.17577v2). README, IR passes, and backend limits verified; raw LICENSE blob and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
