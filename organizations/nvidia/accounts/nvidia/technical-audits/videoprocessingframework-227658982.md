# NVIDIA/VideoProcessingFramework

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/VideoProcessingFramework
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:36:33+00:00

## Project purpose

VPF is being replaced by PyNvVideoCodec library with leaner API and pip install support. The library offers easy-to-use Python APIs, granting access to the core C/C++ video encode/decode capabilities of the Video Codec SDK.

## Why this project is used

Set of Python bindings to C++ libraries which provides full HW acceleration for video decoding, encoding and GPU-accelerated color space and pixel format conversions

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, CMake, C, Cuda, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/PyNvCodec/__init__.py, src/PyNvCodec/inc/PyNvCodec.hpp, src/PyNvCodec/src/PyBufferUploader.cpp, src/PyNvCodec/src/PyCudaBufferDownloader.cpp

## Setup and usage

- Ensure nvcc to your $PATH (most commonly already done by the CUDA installation): export PATH=/usr/local/cuda/bin:$PATH
- Indicate path to your FFMPEG installation (with subfolders bin with DLLs, include, lib): $env:SKBUILD_CONFIGURE_OPTIONS="-DTC_FFMPEG_ROOT=C:/path/to/your/ffmpeg/installation/ffmpeg/"
- Indicate path to your FFMPEG installation (with subfolders bin with DLLs, include, lib): To check whether VPF is correctly installed run the following Python script
- Indicate path to your FFMPEG installation (with subfolders bin with DLLs, include, lib): Please note that some examples have additional dependencies (pip install .[sampels]) that need to be installed via pip.
- Indicate path to your FFMPEG installation (with subfolders bin with DLLs, include, lib): Samples using PyTorch will require an optional extension which can be installed via
- Indicate path to your FFMPEG installation (with subfolders bin with DLLs, include, lib): pip install src/PytorchNvCodec # install Torch extension if needed (optional), requires "torch" to be installed before

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/VideoProcessingFramework/blob/master/README.md
- README SHA: 0adb7480c810bb3f4892b18d949b361589ee862e
- Manifests: CMakeLists.txt, Makefile, pyproject.toml, setup.py, docker/Dockerfile, docs/Makefile
- Sampled source files: src/PyNvCodec/__init__.py, src/PyNvCodec/inc/PyNvCodec.hpp, src/PyNvCodec/src/PyBufferUploader.cpp, src/PyNvCodec/src/PyCudaBufferDownloader.cpp
- Git tree state: captured
- Evidence fingerprint: b3fc5a6e739f704ddf7bac04e50c456e3d0ae52978007a52c1e13cdbc62d63b8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
