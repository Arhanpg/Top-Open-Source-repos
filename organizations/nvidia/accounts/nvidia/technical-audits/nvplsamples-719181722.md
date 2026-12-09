# NVIDIA/NVPLSamples

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NVPLSamples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T00:43:16+00:00

## Project purpose

The NVIDIA Performance Libraries (NVPL) are a collection of high-performance mathematical libraries optimized for NVIDIA aarch64 CPUs.

## Why this project is used

NVIDIA Performance Libraries: Sample code

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Fortran, C, C++, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: nvpl_blas/c/caxpby.c, nvpl_blas/c/caxpy.c, nvpl_blas/c/ccopy.c, nvpl_blas/c/cdotc.c

## Setup and usage

- Installation: * Latest release: **NVPL-26.10**
- CMake Usage: NVPL provides [CMake Package
- CMake Usage: Config](https://cmake.org/cmake/help/latest/manual/cmake-packages.7.html)
- CMake Usage: files for each component library.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NVPLSamples/blob/main/README.md
- README SHA: 21b36837bf2c7c893a4182bb6d6ac7fbed026117
- Manifests: nvpl_blas/CMakeLists.txt, nvpl_fft/CMakeLists.txt, nvpl_lapack/CMakeLists.txt, nvpl_rand/CMakeLists.txt, nvpl_scalapack/CMakeLists.txt, nvpl_sparse/CMakeLists.txt
- Sampled source files: nvpl_blas/c/caxpby.c, nvpl_blas/c/caxpy.c, nvpl_blas/c/ccopy.c, nvpl_blas/c/cdotc.c
- Git tree state: captured
- Evidence fingerprint: cce0ad2799b5d5b8ee87f11b0f332711d3237ebba5bffff38fadcd2ce499fe31

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
