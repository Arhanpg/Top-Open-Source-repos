# NVIDIA/CUDALibrarySamples

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/CUDALibrarySamples
- Default branch inspected: main
- Repository ID: 185834676
- License: Apache-2.0
- Audit status: manual_reviewed
- Manual review scope: upstream README, primary build/package manifest and existing sampled source-file paths inspected; source snippets were not exhaustively traced; no build, tests, service deployment, runtime integration or benchmark run.
- Confidence: high for README-documented features; medium for the stack categories inferred from manifests.

## Project purpose

CUDA Library Samples is NVIDIA's open-source collection of example programs demonstrating the use of GPU-accelerated CUDA libraries for numerical computing, linear algebra, sparse operations, signal processing, image/video processing, random-number generation and compression.

## Why this project is used

Developers use the samples to learn library APIs, understand expected usage patterns, and start their own CUDA applications using NVIDIA's accelerated math and media libraries.

## Core features

- **Dense and lightweight BLAS examples:** Includes cuBLAS, cuBLASLt, cuBLASMp and device-side BLAS extension samples.
- **Tensor and sparse linear algebra:** Includes cuTENSOR, cuTENSORMg, cuSPARSE and cuSPARSELt example groups.
- **Solvers and transforms:** Includes cuSOLVER, cuSOLVERMp, cuDSS transition examples and cuFFT/cuFFTMp samples.
- **Image, video and media processing:** Includes NPP/NPP+, nvJPEG, nvJPEG2000 and nvTIFF encode/decode and processing examples.
- **Random generation and compression:** Includes cuRAND random-number generation and nvCOMP compression/decompression samples.
- **Cryptography and quantum-chemistry samples:** Repository library list also includes cuPQC post-quantum cryptography device examples and cuEST GPU-accelerated quantum chemistry examples.
- **Focused CMake sample targets:** The cuBLASLt CMake project groups individual GEMM/matmul examples such as FP8, NVFP4, grouped and auto-tuning samples.

## Technology stack

- Languages: CUDA C++, C++, C, Python (selected library tooling/examples), Fortran and build/configuration languages
- Frameworks/libraries: CUDA Toolkit; NVIDIA CUDA libraries: cuBLAS/cuBLASLt, cuSPARSE, cuSOLVER, cuFFT, cuRAND, NPP, nvJPEG, nvCOMP and others
- Direct dependency evidence: Library-specific CUDA SDK/runtime and GPU-library dependencies; individual sample requirements vary
- Build/package tools: CMake 3.10+ for cuBLASLt examples, Makefiles in selected subprojects, Python packaging in selected examples
- Runtimes: CUDA runtime and compatible NVIDIA GPU required by GPU samples
- Databases/storage: Not established / not applicable
- Infrastructure: Not established
- Platforms: CUDA-capable NVIDIA GPU systems; exact compute capability and library requirements are sample-specific

## Setup and usage

- Select the library/sample directory relevant to the operation you want to demonstrate; each subdirectory contains its own sample build instructions.
- For cuBLASLt, the CMake project adds individual GEMM/matmul example targets; build with a compatible CUDA Toolkit and the required library dependencies.
- Consult the CUDA Toolkit and GPU Accelerated Libraries documentation linked in the README; no sample was compiled or run.

## Limitations and caveats

- This is a collection of examples, not a single unified application or a full abstraction over all CUDA libraries.
- Build/runtime prerequisites vary among library folders and depend on installed CUDA Toolkit, driver, GPU architecture and library versions.
- README links show sample coverage, not benchmark guarantees or support for every GPU generation.
- No CMake configure, compilation, GPU execution or correctness/performance test was run.

## Evidence and provenance

- Upstream README: https://github.com/NVIDIA/CUDALibrarySamples/blob/main/README.md
- README blob SHA in existing catalogue evidence: `221c2bc22cb303001bf967caeb819af7476bb770`
- Primary manifest inspected: [cuBLASLt/CMakeLists.txt](https://github.com/NVIDIA/CUDALibrarySamples/blob/main/cuBLASLt/CMakeLists.txt)
- Existing sampled source paths recorded in the dossier: cuBLASLt/LtBlk128x128Fp8gemmGroupedSimple/main.cpp, cuBLASLt/LtBlk128x128Fp8Matmul/main.cpp, cuBLASLt/LtDgemmEmulated/main.cpp, cuBLASLt/LtDgemmPresetAlgo/main.cpp
- Company/account mapping: verified in `config/company_accounts.csv`.
- This is a manual documentation-and-manifest review, not an exhaustive source-code, build, test, deployment, security or performance audit.
