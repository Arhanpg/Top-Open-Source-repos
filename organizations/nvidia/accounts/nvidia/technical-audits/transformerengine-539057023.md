# NVIDIA/TransformerEngine

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/TransformerEngine
- Default branch inspected: main
- Repository ID: 539057023
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Confidence: high for documented APIs and package build dependencies; performance claims not independently reproduced.
- Manual review date: 2026-12-18

## Project purpose

Transformer Engine is a library of optimized Transformer building blocks and fused kernels that helps training stacks use lower-precision formats and GPU-specific optimizations without rewriting their whole model implementation.

## Core features

- FP8 training on Hopper, Ada, Blackwell and Rubin platforms as documented by the project.
- MXFP8 and NVFP4 training on Blackwell GPUs.
- Optimized attention, GEMM, normalization, quantization, fused Transformer and Mixture-of-Experts modules.
- PyTorch and JAX APIs with configurable low-precision recipes and scaling metadata management.
- Tensor, sequence, context and expert parallelism integrations, including communication overlap.

## Technology and architecture

- Native C++/CUDA extensions with Python APIs for PyTorch and JAX.
- The reviewed pyproject build dependencies include setuptools, CMake >=3.21, pybind11, Ninja, PyTorch >=2.8, JAX >=0.5.3, Flax, cuDNN frontend and TVM FFI.
- README recommends NVIDIA NGC framework containers for a known-compatible environment.
- The library manages scale factors, amax histories and quantization metadata required by low-precision recipes.

## Limitations and caveats

- Supported precision modes depend on GPU architecture and kernel availability; FP8/FP4 recipes are not interchangeable across all NVIDIA GPUs.
- Build compatibility depends on Python, PyTorch/JAX, CUDA, cuDNN and compiler versions. Use the documented matrix and a matching container rather than assuming a generic pip install is sufficient.
- Low-precision accuracy and throughput are model-, sequence-length-, batch-size- and hardware-dependent.
- No confirmed vulnerability was established by the selected static review.

## Evidence

- [README](https://github.com/NVIDIA/TransformerEngine/blob/main/README.rst)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/TransformerEngine/blob/main/LICENSE)
- [SECURITY.md](https://github.com/NVIDIA/TransformerEngine/blob/main/SECURITY.md)
- [pyproject.toml](https://github.com/NVIDIA/TransformerEngine/blob/main/pyproject.toml)

## Review boundary

Manual static review of README, licence, security policy and build-system metadata. No package build, CUDA kernel compile, PyTorch/JAX workload, distributed run, precision-accuracy evaluation or performance benchmark was performed.
