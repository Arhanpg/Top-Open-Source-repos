---
repository: NVIDIA/TensorRT-LLM
url: https://github.com/NVIDIA/TensorRT-LLM
category: llm-foundation-models
subcategory: inference-engines
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, requirements.txt and composite LICENSE/third-party notices inspected
---

# NVIDIA/TensorRT-LLM

**GitHub:** [https://github.com/NVIDIA/TensorRT-LLM](https://github.com/NVIDIA/TensorRT-LLM)  
**Category:** LLM and foundation-model ecosystem / optimized inference engines  
**Default branch:** `main`  
**Audit status:** Manual static review of the current project overview, dependency manifest and license file. No engine build, model conversion or GPU benchmark was performed.

## Technology stack

- **Primary environment:** Python packaging around a native C++/CUDA inference runtime and specialized GPU kernels.
- **GPU stack:** NVIDIA CUDA, TensorRT-related components, PyTorch, Triton and NVIDIA GPU libraries.
- **Runtime features:** Optimized transformer kernels, model-specific execution paths, quantization, KV-cache handling and distributed inference.
- **Python dependencies:** The inspected requirements include PyTorch, CUDA Python, Transformers, Diffusers, Accelerate, Safetensors, MPI, FastAPI, Prometheus, Triton and a large set of NVIDIA/CUDA kernel libraries.
- **Build system:** Setuptools and pip with native C++/CUDA build dependencies; CMake and Ninja are among the documented build requirements.
- **License:** Apache-2.0 for the project, with separate third-party and model/code notices in the composite LICENSE.

## Core features

- Optimizes inference for large language models and visual-generation models.
- Provides specialized kernels for common operations, an efficient runtime and a Python framework that can be customized and extended.
- Supports quantized inference and model-specific execution optimizations.
- Includes distributed serving, KV-cache and attention optimizations, and examples for different model families and GPU configurations.
- README links to architecture, performance, quick-start and developer documentation.
- Includes evolving APIs and components for inference-oriented agent workloads and visual-generation models.

## Why and how it is useful

TensorRT-LLM is useful when deploying supported LLMs and visual-generation models on NVIDIA GPUs where highly optimized kernels, low-latency inference and large-scale serving matter. It targets hardware-aware inference engineering rather than general-purpose local model training or cross-vendor serving.

## Evidence and verification status

- [Upstream README](https://github.com/NVIDIA/TensorRT-LLM/blob/main/README.md)
- [Build/project configuration](https://github.com/NVIDIA/TensorRT-LLM/blob/main/pyproject.toml)
- [Runtime requirements](https://github.com/NVIDIA/TensorRT-LLM/blob/main/requirements.txt)
- [Composite LICENSE and third-party notices](https://github.com/NVIDIA/TensorRT-LLM/blob/main/LICENSE)
- Verified: project role, CUDA/PyTorch/runtime dependency families, documented GPU-oriented scope, Python version badges in README and Apache-2.0 project license.
- **Version sensitivity:** The inspected README badges list Python 3.10/3.12, CUDA 13.4.1 and PyTorch 2.14.0 for that branch snapshot; the dependency file also pins a narrow set of CUDA/Triton/kernel packages. Match the environment to the current release guide rather than mixing arbitrary CUDA/PyTorch versions.
- **Third-party licensing caveat:** The composite LICENSE lists multiple external projects and their licenses. It also identifies an LTX-2 code subtree subject to the separate LTX-2 Community License Agreement. Do not assume every file under the repository is governed only by Apache-2.0.
- Not verified: build success, supported-model coverage for a particular checkpoint, GPU performance, numerical parity, deployment scaling or production reliability.
