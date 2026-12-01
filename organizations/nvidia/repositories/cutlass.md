# CUTLASS — CUDA Linear Algebra and GEMM Building Blocks

- **Company association:** NVIDIA
- **Upstream:** [NVIDIA/cutlass](https://github.com/NVIDIA/cutlass)
- **Default branch inspected:** `main`
- **Review status:** Manual README and CMake review
- **License:** GitHub metadata reports `NOASSERTION`; the inspected CMake file contains a BSD-3-Clause SPDX header. Verify the repository-level licensing notices before redistribution.
- **Evidence:** [README](https://github.com/NVIDIA/cutlass/blob/main/README.md) · [CMakeLists.txt](https://github.com/NVIDIA/cutlass/blob/main/CMakeLists.txt)

## What the repository is about

CUTLASS (CUDA Templates for Linear Algebra Subroutines) is a collection of abstractions for implementing high-performance matrix-matrix multiplication (GEMM) and related computations on NVIDIA GPUs. It decomposes computation, parallelization and data movement into reusable components that can be specialized for tile shapes, data types and algorithms.

CUTLASS 4 also includes Python-native domain-specific language interfaces built around CuTe concepts, alongside its C++ abstractions.

## Why GPU developers use it

High-performance GPU kernels require careful control of data movement, tiling, synchronization, hardware execution hierarchy and numeric formats. CUTLASS gives kernel authors reusable abstractions and examples so they can build or tune linear-algebra kernels rather than starting every kernel from raw CUDA operations.

## Core features documented upstream

1. **GEMM abstractions:** reusable building blocks for matrix multiplication and related computations.
2. **Hierarchical decomposition:** abstractions for computation/data movement at different levels of the GPU parallelization hierarchy.
3. **Tunable kernel policies:** customization of tiling sizes, data types and algorithmic policy.
4. **Mixed-precision and specialized data types:** README lists FP64, FP32, TF32, FP16, BF16, FP8 variants, block-scaled formats and narrow integer formats, subject to architecture support.
5. **Tensor Core programming:** examples and abstractions target high-throughput Tensor Core operations.
6. **CuTe DSL:** Python-native interfaces expose layouts, tensors, hardware atoms and thread/data hierarchy while aligning with the CuTe C++ model.
7. **Framework integration:** the README describes direct integration with deep-learning frameworks without requiring user-written glue code for the DSL workflows.
8. **Architecture-specific examples:** the project includes kernels and examples for NVIDIA GPU generations; exact support depends on the CUDA toolkit and target architecture.

## Technology stack

| Area | Evidence-backed details |
|---|---|
| Languages / programming models | C++, CUDA C++, Python CuTe DSL |
| Build system | CMake |
| Language standards in inspected build | C++17 and CUDA C++17 |
| GPU toolchain | CUDA Toolkit / NVCC; CMake warns that CUDA 11.4+ is required and recommends 11.8+ |
| Other build prerequisites | Python 3 interpreter |
| Target hardware | NVIDIA GPUs, including architectures explicitly listed in the README |
| Key computation domain | GEMM and related high-performance linear algebra |

## Build and compatibility considerations

The top-level CMake configuration locates the CUDA toolkit and configures the CUDA language. It sets C++17 and CUDA17 standards and exposes options for library, examples, tools, profiler and testing targets. The actual supported architecture set depends on the CUDA toolkit version and project configuration.

The README identifies CuTe DSL as public beta in the inspected version text. Treat DSL APIs and migration guidance as version-sensitive.

## Practical fit

CUTLASS is relevant to GPU kernel engineers, framework authors, researchers and performance specialists implementing custom matrix operations, fused kernels or specialized tensor-core workloads. It is a low-level development toolkit, not a drop-in high-level deep-learning framework.

## Review boundary

This brief is based on the current README and top-level CMake configuration. It does not benchmark kernels, verify architecture-specific throughput, build examples or inspect the full kernel implementation.

## Upstream references

- [Repository](https://github.com/NVIDIA/cutlass)
- [README](https://github.com/NVIDIA/cutlass/blob/main/README.md)
- [CMake configuration](https://github.com/NVIDIA/cutlass/blob/main/CMakeLists.txt)
- [C++ Quick Start](https://docs.nvidia.com/cutlass/latest/media/docs/cpp/quickstart.html)
