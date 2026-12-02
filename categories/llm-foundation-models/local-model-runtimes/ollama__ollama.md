---
repository: ollama/ollama
url: https://github.com/ollama/ollama
category: llm-foundation-models
subcategory: local-model-runtimes
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
capture_date: 2026-12-02
audit_status: report_static_primary_source_review
maturity_as_reported: P1 / T1 / E1 / Production-oriented.
---

# ollama/ollama

**GitHub:** [https://github.com/ollama/ollama](https://github.com/ollama/ollama)  
**Category:** llm-foundation-models / local-model-runtimes  
**Source-report category:** 2. LLMs and Foundation Models  
**Stars in report (2026-12-02):** 188,800  
**License in report:** MIT  
**Audit status:** Static primary-source review as recorded in the uploaded Batch 1 report; no local compile or runtime test is claimed.  



## What it does

Packages local LLM execution into a Docker-like single-command developer UX (ollama pull, ollama run) with content-addressed storage, automatic quantization selection, and an OpenAI-compatible HTTP endpoint on port 11434.

## Why it is useful

Lowest-friction on-ramp for solo developers running local models across macOS, Linux, and Windows, bridging both llama.cpp and Apple's MLX engine.

## Core features

One-command model lifecycle, OpenAI/Anthropic compatibility modules (openai/, anthropic/), native Apple Silicon MLX runner (mlx/, mlxrunner/), thinking/tool- calling parsers (thinking/, tools/), systemd service setup, CUDA/ROCm v7 support, and official Python/JS SDKs.

## Technology stack

Go (main.go, go.mod, server/, cmd/), C/C++ (CMakeLists.txt, llama/), MLX (MLX_VERSION, MLX_C_VERSION), Docker (ollama/ollama).

## Architecture

Go daemon managing content-addressed model blobs and request scheduling atop pluggable llama.cpp and MLX inference runners.

## Installation and quick start

curl -fsSL https://ollama.com/install.sh | sh (macOS/Linux) or irm https://ollama.com/install.ps1 | iex (Windows); pip install ollama or npm i ollama.

## Practical use cases and integration

Local development, offline coding agents (OpenCode, AutoClip, CrewAI, Spring AI, Docling+Qdrant), and workstation prototyping.

## Community and trend evidence

Ranked #17 on harn.app (175k★ Jul → 188.8k★ Dec 2026); featured across 2026 local inference guides (kubesimplify, qovery.com, leetllm.com).

## License and security

MIT License; permissive for commercial use; bind to loopback (127.0.0.1) rather than public network interfaces.

## Limitations and risks

Weak multi-user concurrency (OLLAMA_NUM_PARALLEL defaults to 1; throughput degrades sharply under parallel load vs. vLLM); abstracts away low-level runtime flags and FP8/NVFP4 datacenter tuning.

## Engineering value score

9.16 / 10 (Usefulness: 9.5 | Popularity: P1 (C:10.0) | Trend: T1 (A:9.5) — U:9.5 P:9.8 I:8.2 Q:8.8 D:9.2 C:10.0 A:9.5 N:8.0 G:9.6 R:8.0).

## Evidence and audit status

Directly browsed GitHub repo and Linux installation docs (github.com/ollama/ollama, docs.ollama.com/linux). README, module tree, and manual install verified; raw go.mod and runtime untested.

**Verification boundary:** this dossier preserves static findings from the Batch 1 report. It does not imply an independent re-run of builds, tests, benchmarks, deployment, or security scans.
