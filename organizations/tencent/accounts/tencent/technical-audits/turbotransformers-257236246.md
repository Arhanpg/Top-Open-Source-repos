# Tencent/TurboTransformers

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/TurboTransformers
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T01:40:46+00:00

## Project purpose

The WeChat AI open-sourced TurboTransformers with the following characteristics.

## Why this project is used

a fast and user-friendly runtime for transformer inference (Bert, Albert, GPT2, Decoders, etc) on CPU and GPU.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Cuda, CMake, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: contexttimer, future, onnx, transformers
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: turbo_transformers/core/allocator/allocator_api.cpp, turbo_transformers/core/allocator/allocator_api.h, turbo_transformers/core/allocator/allocator_api_test.cpp, turbo_transformers/core/allocator/allocator_impl.cpp

## Setup and usage

- Installation: Note that the building scripts only apply to specific OS and software (Pytorch, OpenNMT, transformers, etc.) versions.
- Installation: Please adjust them according to your needs.
- Usage: TurboTransformers provides C++ / python API interfaces. We hope to do our best to adapt to a variety of online environments to reduce the difficulty of development for users.

## Limitations and caveats

- Known Issues: 1. The results of Turbo Transformers may be different from the results of PyTorch after 2 digits behind the decimal point.
- Known Issues: The diff mainly comes from Bert Output Layer. We use an approximate GELU algorithm, which may be different from PyTorch.
- Known Issues: 2. Turbo and PyTorch share the same MKL. MKL of PyTorch 1.5.0 may slow in Turbo. Reasons need to be determined.
- Known Issues: Download PyTorch version to 1.1.0 will improve Turbo's Performance.
- Known Issues: 3. onnxruntime-cpu==1.4.0 and onnxruntime-gpu==1.3.0 can not work simultaneously.

## Evidence and provenance

- README: https://github.com/Tencent/TurboTransformers/blob/master/README.md
- README SHA: e84f3e6205ea8cf94013251305452dd502cbe7cd
- Manifests: CMakeLists.txt, requirements.txt, 3rd/CMakeLists.txt, benchmark/CMakeLists.txt, example/CMakeLists.txt, turbo_transformers/CMakeLists.txt
- Sampled source files: turbo_transformers/core/allocator/allocator_api.cpp, turbo_transformers/core/allocator/allocator_api.h, turbo_transformers/core/allocator/allocator_api_test.cpp, turbo_transformers/core/allocator/allocator_impl.cpp
- Git tree state: captured
- Evidence fingerprint: 73c80de1710589e796ce91a62a908253a8c71191fa64676b8021b65a2fc38dc2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
