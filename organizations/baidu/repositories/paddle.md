# PaddlePaddle — Distributed Deep Learning Framework

- **Company association:** Baidu (project maintained under the affiliated [PaddlePaddle](https://github.com/PaddlePaddle) GitHub account)
- **Upstream:** [PaddlePaddle/Paddle](https://github.com/PaddlePaddle/Paddle)
- **Default branch inspected:** `develop`
- **Review status:** Manual README, pyproject and CMake review
- **License:** Apache-2.0
- **Evidence:** [README](https://github.com/PaddlePaddle/Paddle/blob/develop/README.md) · [pyproject.toml](https://github.com/PaddlePaddle/Paddle/blob/develop/pyproject.toml) · [CMakeLists.txt](https://github.com/PaddlePaddle/Paddle/blob/develop/CMakeLists.txt)

## What the repository is about

PaddlePaddle (also known as 飞桨) is a deep-learning framework developed from industrial practice. The README describes it as a platform spanning the core framework, model libraries, development kits, tools and components, with support for single-machine and distributed training and cross-platform deployment.

## Why developers and organizations use it

The framework provides tensor computation and model-training infrastructure for building and deploying machine-learning systems. The README positions it for industrial use cases across sectors such as manufacturing, agriculture and enterprise services, and emphasizes distributed training, model inference and support for multiple hardware stacks.

## Core features documented upstream

1. **Dynamic and static graph modes:** README describes unified dynamic/static graphs.
2. **Automatic parallelism:** automatic discovery of distributed parallel strategies from limited tensor partitioning annotations is listed as a framework capability.
3. **Training and inference:** integrated workflow for training and inference, including large-model workflows.
4. **Scientific computing:** high-order automatic differentiation, complex-number operations and Fourier transforms are highlighted.
5. **Neural-network compiler:** README describes compiler support for training and inference across diverse model types.
6. **Heterogeneous hardware adaptation:** standardized interfaces are described for multiple chip/software stacks.
7. **Distributed training:** README and project description emphasize distributed training; CMake exposes MPI as an optional build integration.
8. **Hardware/backend options:** CMake exposes optional CUDA, ROCm, Baidu XPU, TensorRT, OpenVINO, ONNX Runtime and other platform integrations.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Core languages | C and C++ are project languages; Python is part of the framework/package ecosystem |
| Build system | CMake |
| Python tooling | Python project configuration in pyproject.toml; Ruff formatting/lint configuration targets Python 3.10 |
| GPU integration | Optional CUDA backend and related build switches |
| Other accelerator/runtime integrations | CMake options include Baidu XPU variants, ROCm, TensorRT, OpenVINO, ONNX Runtime and IPU |
| Parallel computing | MPI option is exposed in CMake |
| Platform | Linux/Windows/macOS-related build paths are present in the build configuration; exact support is option and release dependent |

## Build and configuration considerations

The root CMake configuration contains mutually exclusive backend checks—for example, CUDA cannot be configured simultaneously with ROCm or some XPU options. This means an installation must be built for the intended accelerator/backend combination. The README directs users to the official quick-install guide for supported release packages.

## Practical fit

PaddlePaddle is relevant to deep-learning model development, training, inference and deployment in environments that need a broad framework with multiple compute-backend options. Before deployment, select the matching Paddle release, Python version, CUDA or accelerator stack and platform instructions.

## Review boundary

This brief is based on the upstream README, Python project configuration and CMake build options. No Paddle build, model training, distributed run or accelerator compatibility test was performed.

## Upstream references

- [Repository](https://github.com/PaddlePaddle/Paddle)
- [README](https://github.com/PaddlePaddle/Paddle/blob/develop/README.md)
- [CMake configuration](https://github.com/PaddlePaddle/Paddle/blob/develop/CMakeLists.txt)
- [Installation guide](https://www.paddlepaddle.org.cn/install/quick)
- [Documentation](https://www.paddlepaddle.org.cn/documentation/docs/en/guides/index_en.html)
