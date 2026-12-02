---
repository: ggml-org/llama.cpp
url: https://github.com/ggml-org/llama.cpp
category: llm-foundation-models
subcategory: inference-engines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# ggml-org/llama.cpp

**GitHub:** [https://github.com/ggml-org/llama.cpp](https://github.com/ggml-org/llama.cpp)  
**Category:** llm-foundation-models / inference-engines  
**Source-report category:** 2. LLMs and Foundation Models  
**Stars in report (2026-12-02):** 137,000  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Runs LLM and VLM inference in portable, dependency-free C/C++ across CPUs and heterogeneous GPUs using 1.5-bit to 8-bit integer quantization and the GGUF format, eliminating CUDA-only datacenter lock-in.

## Why it is useful

Foundational local inference engine powering Ollama, LM Studio, Jan, and mobile/Android deployments; 100% MIT with zero proprietary tier.

## Core features

Backends across CPU, CUDA, Metal, Vulkan, SYCL, HIP; GGUF conversion tools (convert_hf_to_gguf.py, convert_lora_to_gguf.py); OpenAI-compatible HTTP server (llama serve); grammar-constrained generation (grammars/); DFlash speculative decoding (PR #22105, Jun 28, 2026); multi-GPU offloading.

## Technology stack

Pure C/C++ (ggml/, src/, common/), Python conversion tools (gguf- py/), CMake (CMakeLists.txt, CMakePresets.json), Makefile, Nix (flake.nix), Docker, XCFramework scripts.

## Architecture

Layered tensor library (ggml) separated from model execution (src/), quantization/grammar helpers (common/), and CLI/server binaries (tools/, ui/), enabling direct embedding as a C/C++ library.

## Installation and quick start

curl -LsSf https://llama.app/install.sh | sh (macOS/Linux) or irm https://llama.app/install.ps1 | iex (Windows); run llama cli -hf ggml-org/Qwen3.5-0.8B- GGUF or llama serve -hf ....

## Practical use cases and integration

Edge/laptop inference, CPU-only deployments, embedded C++/Rust/Android local assistants, and deterministic single-user serving (a July 2026 Kubesimplify sequential test on NVIDIA DGX Spark measured 102.26 tok/s warm decode—about 8% ahead of Ollama's full-request wall time on byte-identical GGUF weights).

## Community and trend evidence

Joined Hugging Face Feb 2026 (huggingface.co/blog/ggml-joins-hf); scored 4.0/5 ("strong") on Open Source AI Map (aipotluck.org); featured across 2026 inference guides (qovery.com, leetllm.com, kubesimplify).

## License and security

Pure MIT License verified (LICENSE, copyright 2023–2026 The ggml authors); zero commercial restrictions.

## Limitations and risks

Trails vLLM/SGLang/TensorRT-LLM on high-concurrency datacenter GPU throughput; requires choosing quantization levels (Q4_K_M, Q5_K_M, Q8_0) per memory/quality tradeoff.

## Engineering value score

9.55 / 10 (Usefulness: 9.8 | Popularity: P1 (C:10.0) | Trend: T1 (A:10.0) — U:9.8 P:9.8 I:9.6 Q:9.2 D:8.5 C:10.0 A:10.0 N:9.5 G:9.5 R:9.5).

## Evidence and audit status

Directly browsed GitHub repo, directory layout, build files, and independent evaluations (github.com/ggml-org/llama.cpp, aipotluck.org, kubesimplify). README and build structure verified; raw CMakeLists.txt and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
