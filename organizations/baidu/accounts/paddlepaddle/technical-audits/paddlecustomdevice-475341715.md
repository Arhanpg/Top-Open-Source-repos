# PaddlePaddle/PaddleCustomDevice

- Company: Baidu
- Account: PaddlePaddle
- Repository: https://github.com/PaddlePaddle/PaddleCustomDevice
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:12:51+00:00

## Project purpose

简体中文 | English | 日本語

## Why this project is used

PaddlePaddle custom device implementaion. (『飞桨』自定义硬件接入实现)

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Cuda, CMake, Shell, C, Objective-C++, Vim Script, Linker Script
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: backends/intel_hpu/custom_ops/src/fake_gpu_kernels.cc, backends/intel_hpu/custom_ops/src/fused_index_select.cc, backends/intel_hpu/custom_ops/src/fused_moe.cc, backends/intel_hpu/custom_ops/src/index_copy.cc

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/PaddlePaddle/PaddleCustomDevice/blob/develop/README.md
- README SHA: a8ba929b3582ee02fc773fc0f20a1b32a182e5a7
- Manifests: backends/biren_gpu/CMakeLists.txt, backends/custom_cpu/CMakeLists.txt, backends/gcu/CMakeLists.txt, backends/iluvatar_gpu/CMakeLists.txt, backends/intel_gpu/CMakeLists.txt, backends/intel_hpu/CMakeLists.txt
- Sampled source files: backends/intel_hpu/custom_ops/src/fake_gpu_kernels.cc, backends/intel_hpu/custom_ops/src/fused_index_select.cc, backends/intel_hpu/custom_ops/src/fused_moe.cc, backends/intel_hpu/custom_ops/src/index_copy.cc
- Git tree state: captured
- Evidence fingerprint: efa4c3ac663341ec70e72d05553e096e5f43854fb12fda248aea9b4eb2fb110a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
