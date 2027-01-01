# NVIDIA/nvidia-hpcg

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-hpcg
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:48:40+00:00

## Project purpose

NVIDIA HPCG is based on the HPCG benchmark and optimized for performance on NVIDIA accelerated HPC systems.

## Why this project is used

NVIDIA HPCG is based on the HPCG benchmark and optimized for performance on NVIDIA accelerated HPC systems.

## Core features

- The NVIDIA HPCG benchmark exploits NVIDIA high-performance math libraries: cuSPARSE and NVPL Sparse to achieve the highest possible performance for Sparse Matri: The NVIDIA HPCG benchmark exploits NVIDIA high-performance math libraries: cuSPARSE and NVPL Sparse to achieve the highest possible performance for Sparse Matrix-vector multiplication (SpMV) and Sparse Matrix triangular solvers (SpSV) on NVIDIA GPUs and Grace CPUs.
  - Evidence: README.md#Main Features
- The NVIDIA HPCG benchmark supports highly configurable command line parameters to decide:: The NVIDIA HPCG benchmark supports highly configurable command line parameters to decide:
  - Evidence: README.md#Main Features
- Problem sizes for the GPU and Grace CPU: Problem sizes for the GPU and Grace CPU
  - Evidence: README.md#Main Features
- 3D rank grid shape: 3D rank grid shape
  - Evidence: README.md#Main Features
- Execution modes: CPU-only, GPU-only and heterogeneous: Execution modes: CPU-only, GPU-only and heterogeneous
  - Evidence: README.md#Main Features
- Point-to-point communication: MPI_Host (Send/Recv), MPI_Host_Alltoallv, MPI_CUDA_Aware, MPI_CUDA_Aware_Alltoallv, and NCCL: Point-to-point communication: MPI_Host (Send/Recv), MPI_Host_Alltoallv, MPI_CUDA_Aware, MPI_CUDA_Aware_Alltoallv, and NCCL
  - Evidence: README.md#Main Features
- NUMA-related configurations: NUMA-related configurations
  - Evidence: README.md#Main Features
- The supported sparse storage format in the NVIDIA HPCG benchmark is the standard sliced-ELLPACK format (SELL).: The supported sparse storage format in the NVIDIA HPCG benchmark is the standard sliced-ELLPACK format (SELL).
  - Evidence: README.md#Main Features

## Technology stack

- Languages: C++, Cuda, Shell, Makefile, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.cpp, src/CG.cpp, src/CG.hpp, src/CG_ref.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

- Supported Platforms: * The NVIDIA HPCG benchmark supports GPU-only execution on x86 and NVIDIA Grace CPU systems with NVIDIA Ampere GPU architecture (sm80) and NVIDIA Hopper GPU architecture (sm90), CPU only execution for NVIDIA Grace CPUs, and heterogeneous GPU-Grace execution for NVIDIA Grace Hopper superchips.
- Supported Platforms: * NVIDIA HPCG only supports Linux operating systems.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-hpcg/blob/master/README.md
- README SHA: 2e08ab8b8b57d4dd1f7e5ae108cf0f4fa89725d8
- Manifests: Makefile, nvidia-cpu/Makefile
- Sampled source files: src/main.cpp, src/CG.cpp, src/CG.hpp, src/CG_ref.cpp
- Git tree state: captured
- Evidence fingerprint: 5b5664ec4f13601861f7fe21df8e4600237c5eb060da19dd93ac195eb4cc1a60

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
