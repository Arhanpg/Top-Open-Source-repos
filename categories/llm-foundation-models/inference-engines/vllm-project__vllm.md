---
repository: vllm-project/vllm
url: https://github.com/vllm-project/vllm
category: llm-foundation-models
subcategory: inference-engines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# vllm-project/vllm

**GitHub:** [https://github.com/vllm-project/vllm](https://github.com/vllm-project/vllm)  
**Category:** llm-foundation-models / inference-engines  
**Source-report category:** 2. LLMs and Foundation Models  
**Stars in report (2026-12-02):** 98,000  
**License in report:** Apache-2.0  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

High-throughput, memory-efficient distributed inference and serving engine for LLMs, MoEs, VLMs, and embedding models using PagedAttention and continuous batching—cutting KV-cache memory waste from 60–80% in naive serving to under 4% and achieving 2–4× higher throughput than prior serving systems (14–24× over naive Hugging Face Transformers, per the PagedAttention paper and vLLM project benchmarks summarized by Qovery).

## Why it is useful

Recommended as the default production GPU serving engine across multiple 2026 engineering guides (ranjankumar.in, qovery.com, leetllm.com), particularly after Hugging Face made TGI read-only on March 21, 2026.

## Core features

PagedAttention, continuous batching, chunked prefill, automatic prefix caching (Prometheus vllm:prefix_cache_hits_total), piecewise/full CUDA & HIP graphs, torch.compile, multi-LoRA, speculative decoding (EAGLE, DFlash, n-gram, suffix), quantization (FP8, MXFP8/MXFP4, NVFP4, INT8/INT4, GPTQ/AWQ, GGUF, TorchAO), tensor/pipeline/data/expert/context parallelism, and disaggregated prefill/decode across 200+ Hugging Face architectures.

## Technology stack

Python (vllm/, pyproject.toml, setup.py), PyTorch, C/C++ (csrc/, CMakeLists.txt), Rust (rust/, rust-toolchain.toml), CUDA/HIP, Triton, FlashAttention, FlashInfer, FlashMLA, CUTLASS, CuTeDSL.

## Architecture

Modular Python orchestration wrapping compiled C++/CUDA/Rust kernels and hardware plugins for NVIDIA, AMD ROCm, x86/ARM/PowerPC CPUs, Google TPUs, Intel Gaudi, IBM Spyre, Huawei Ascend, and Apple Silicon.

## Installation and quick start

uv pip install vllm && vllm download-kernels, then launch OpenAI-compatible serving via vllm serve <model-id>.

## Practical use cases and integration

Multi-user production APIs, Kubernetes clusters under llm-d, multi-GPU MoE serving (DeepSeek-V3/V4, Qwen-MoE), and enterprise RAG/agent inference backends.

## Community and trend evidence

Recommended as "vLLM by Default" in Sep 2026 (ranjankumar.in) and Nov 2026 (qovery.com, leetllm.com); serves as upstream serving core for CNCF llm-d v1.0.

## License and security

Apache-2.0 (LICENSE verified); permissive commercial use with explicit patent grant; bind behind an authenticated reverse proxy in production.

## Limitations and risks

High GPU VRAM footprint vs. llama.cpp; self-hosting loses on cost against token APIs at low GPU utilization (~5% duty cycle costs ~20× per token per Qovery analysis); raw pyproject.toml dependency list not directly retrieved in Batch 1.

## Engineering value score

9.53 / 10 (Usefulness: 9.8 | Popularity: P1 (C:10.0) | Trend: T1 (A:10.0) — U:9.8 P:9.5 I:9.8 Q:9.0 D:9.0 C:10.0 A:10.0 N:9.0 G:9.8 R:9.0).

## Evidence and audit status

Directly browsed GitHub repo, docs, and 2026 serving guides (github.com/vllm-project/vllm, docs.vllm.ai, ranjankumar.in, qovery.com). README and source tree verified; raw manifest and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
