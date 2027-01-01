# NVIDIA/nvImageCodec

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvImageCodec
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:12:16+00:00

## Project purpose

The nvImageCodec is an open-source library of accelerated codecs with unified interface. It is designed as a framework for extension modules which delivers codec plugins.

## Why this project is used

A nvImageCodec library of GPU- and CPU- accelerated codecs featuring a unified interface

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, C++, Python, CMake, C, Shell, Cuda, Batchfile, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: example/nvimproc/main.cpp, example/nvimtrans/main.cpp, python/main.cpp, src/builtin_modules.cpp

## Setup and usage

- Manual installation of nvJPEG library: If you do not have CUDA Toolkit installed, or you would like install nvJPEG library independently, you can install it manually as a Python package
- Manual installation of nvJPEG library: | CUDA version | Instructions |
- Manual installation of nvJPEG library: | ------------ | -------------------------------- |
- Manual installation of nvJPEG library: | CUDA 12.x | pip install nvidia-nvjpeg-cu12 |
- Manual installation of nvJPEG library: | CUDA 13.x | pip install nvidia-nvjpeg-cu13 |
- Manual installation of nvJPEG2000 library: nvJPEG2000 library can be installed in the system, or installed as a Python package. For the latter, follow the instructions below.
- Manual installation of nvJPEG2000 library: | CUDA version | Instructions |
- Manual installation of nvJPEG2000 library: | --------------------------- | ---------------------------------------- |

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvImageCodec/blob/main/README.md
- README SHA: 5c8d7d7de37f5b8b87d235a2b1f1cc0cc1387294
- Manifests: CMakeLists.txt, example/CMakeLists.txt, extensions/CMakeLists.txt, external/CMakeLists.txt, python/CMakeLists.txt, src/CMakeLists.txt
- Sampled source files: example/nvimproc/main.cpp, example/nvimtrans/main.cpp, python/main.cpp, src/builtin_modules.cpp
- Git tree state: captured
- Evidence fingerprint: 92260720537e17adc7f373b3bbd9a36d110569bb44a7f12a2ab7c39be1ea061d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
