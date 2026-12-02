---
repository: pytorch/pytorch
url: https://github.com/pytorch/pytorch
category: ai-machine-learning
subcategory: deep-learning
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, pyproject.toml, root LICENSE and source-tree layout inspected
---

# pytorch/pytorch

**GitHub:** [https://github.com/pytorch/pytorch](https://github.com/pytorch/pytorch)  
**Category:** AI and machine learning / deep learning frameworks  
**Default branch:** `main`  
**Audit status:** Manual static review of project documentation, build configuration and license. No source build, wheel installation or training benchmark was run.

## Technology stack

- **Primary interfaces:** Python API and C++ core/library.
- **Tensor and autograd:** `torch` tensor library, `torch.autograd` automatic differentiation, `torch.nn` neural-network modules, data utilities and multiprocessing.
- **Build system:** CMake-based native build orchestrated with Scikit-Build-Core and Ninja; project includes C++/CUDA source, code generation and vendored native dependencies.
- **Accelerators:** README documents NVIDIA CUDA, AMD ROCm and Intel GPU support paths; supported binaries and build prerequisites depend on platform and accelerator versions.
- **Packaging:** Python wheels plus source-build workflow; `pyproject.toml` shows build-time dependencies and platform/compiler handling. The release wheel can inject CUDA/ROCm/XPU-specific dependencies.
- **License:** The root LICENSE is BSD-style with three redistribution/non-endorsement conditions; check the repository's third-party notices for bundled components.

## Core features

- GPU-accelerated tensor computing with NumPy-like operations.
- Tape-based automatic differentiation for differentiable tensor operations.
- Neural-network layers and modules integrated with autograd.
- Data loading and utilities, including multiprocessing with tensor memory sharing.
- Research-oriented imperative/dynamic execution, allowing model behavior to be changed in ordinary Python code.
- Native extensions and custom C++/CUDA operators.
- Source builds and prebuilt binaries for supported platforms; the README also documents Docker images and previous-version installation.

## Why and how it is useful

PyTorch is a general-purpose foundation for deep-learning research and production training/inference. It underpins many vision, speech, NLP, generative-AI and multimodal implementations, and it is especially useful when model code requires flexible Python control flow, custom layers, GPU acceleration or low-level extensions.

## Evidence and verification status

- [Upstream README](https://github.com/pytorch/pytorch/blob/main/README.md)
- [Build/package configuration](https://github.com/pytorch/pytorch/blob/main/pyproject.toml)
- [Root LICENSE](https://github.com/pytorch/pytorch/blob/main/LICENSE)
- Verified: project component descriptions, Python/C++ build structure, GPU backend installation paths and source-build configuration.
- **Build caveat:** Building from source is a substantial C++/CUDA toolchain task; the README recommends using prebuilt binaries for normal installation. Exact GPU support depends on the release, driver, compiler and hardware matrix.
- **License caveat:** PyTorch's top-level license does not erase the separate licenses and notices of bundled third-party components.
- Not verified: installation, compilation, runtime numerical correctness, speed claims, accelerator parity or any model-specific performance.
