# Tencent/WeChat-TFCC

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/WeChat-TFCC
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T09:03:27+00:00

## Project purpose

TFCC is a C++ deep learning inference framework.

## Why this project is used

TFCC is a C++ deep learning inference framework.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Cuda, CMake, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: tfcc_runtime/main.cpp, tfcc/core/allocators/tfcc_allocator.cpp, tfcc/core/allocators/tfcc_allocator.h, tfcc/core/allocators/tfcc_flexallocator.cpp

## Setup and usage

- Quick Start: The script generator.py can convert onnx model or tensorflow model to tfcc model. The docs Convert ONNX Model and Convert TF Model show the details.
- Quick Start: There is a simple way to load a model as following code:
- Quick Start: // load tfcc model to a string.
- Quick Start: std::string modelData = load_data_from_file(path);
- Quick Start: tfcc::runtime::Model model(modelData);
- Quick Start: Finally run the model
- Quick Start: tfcc::runtime::data::Inputs inputs;
- Quick Start: tfcc::runtime::data::Outputs outputs;

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/WeChat-TFCC/blob/master/README.md
- README SHA: 66f6512439ffaa76df1aa41b16bb7d1f12aba3bb
- Manifests: samples/CMakeLists.txt, tfcc/CMakeLists.txt, tfcc_runtime/CMakeLists.txt, tfcc/core/CMakeLists.txt, tfcc/cuda/CMakeLists.txt, tfcc/mkl/CMakeLists.txt
- Sampled source files: tfcc_runtime/main.cpp, tfcc/core/allocators/tfcc_allocator.cpp, tfcc/core/allocators/tfcc_allocator.h, tfcc/core/allocators/tfcc_flexallocator.cpp
- Git tree state: captured
- Evidence fingerprint: 7b8f3e2823eb9fda69456aea7f3fd69b3aa460fb7b52170bd5d939c401dd160e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
