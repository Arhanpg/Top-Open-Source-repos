---
repository: unslothai/unsloth
url: https://github.com/unslothai/unsloth
category: ai-machine-learning
subcategory: llm-fine-tuning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, LICENSE and optional dependency groups inspected
---

# unslothai/unsloth

**GitHub:** [https://github.com/unslothai/unsloth](https://github.com/unslothai/unsloth)  
**Category:** AI and machine learning / LLM fine-tuning and local model tooling  
**Default branch:** `main`  
**Audit status:** Manual static review of README, package metadata, optional dependency groups and license. No installation, model run or speed benchmark was performed.

## Technology stack

- **Language/runtime:** Python 3.9 to below 3.15 in the inspected package metadata.
- **Core package:** PyTorch-oriented model fine-tuning and inference utilities, including the Unsloth package and Unsloth Zoo companion dependency.
- **Acceleration:** CUDA/Triton and platform-specific GPU paths are documented; README also advertises AMD, Intel, CPU and Vulkan paths. Actual availability is model-, platform- and backend-dependent.
- **Fine-tuning ecosystem:** Hugging Face Hub, Transformers, Accelerate, PEFT, Datasets, Safetensors and GGUF tooling appear in optional/runtime dependency groups.
- **Desktop / Studio layer:** Tauri desktop application assets, a local web UI and backend services; optional Studio dependencies include FastAPI, Uvicorn, Pydantic, FastMCP and data-processing utilities.
- **Packaging:** Setuptools with dynamic version metadata and a CLI entry point named `unsloth`.
- **License:** Apache-2.0 for the repository code.

## Core features

- Provides optimized workflows for LLM fine-tuning, including LoRA, QLoRA, full fine-tuning, pretraining and reinforcement-learning approaches such as DPO and GRPO.
- Supports model execution, conversion/export and serving workflows, including GGUF and other quantized/export formats described by the project.
- Includes Unsloth Core for code-based workflows, Unsloth Studio as a local web UI, and a native desktop application.
- Offers local model access for coding agents, MCP integrations, tool calling, browser/computer-use workflows, search and RAG.
- Documents dataset construction from formats such as PDF, CSV and DOCX.
- Provides CLI commands to connect local models to selected coding-agent clients.

## Why and how it is useful

Unsloth is useful for developers who want to fine-tune or serve open-weight models with memory- and throughput-oriented optimizations, while also offering a desktop/local interface for model use. It is particularly relevant to LoRA/QLoRA experimentation, local model workflows and coding-agent integrations. Its separate Core, Studio and Desktop surfaces should be evaluated independently when selecting deployment components.

## Evidence and verification status

- [Upstream README](https://github.com/unslothai/unsloth/blob/main/README.md)
- [Package metadata](https://github.com/unslothai/unsloth/blob/main/pyproject.toml)
- [Root LICENSE](https://github.com/unslothai/unsloth/blob/main/LICENSE)
- Verified: Python range, project surfaces, training methods and integration areas described in README, package dependencies, optional extras and Apache-2.0 code license.
- **Performance caveat:** The README advertises speed and VRAM improvements (including 2× training and 70% less VRAM in some project descriptions); those are vendor claims and vary with model, GPU, batch, sequence length, precision, and baseline. They were not independently benchmarked in this audit.
- **Model licensing caveat:** The repository's Apache-2.0 code license does not relicense model weights, datasets or the third-party models the application can load.
- Not verified: installation, hardware/backend coverage, training correctness, accuracy parity, memory reduction, throughput, remote-access security or production readiness.
