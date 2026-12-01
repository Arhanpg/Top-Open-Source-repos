# NVIDIA/FasterTransformer

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/FasterTransformer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:49:25+00:00

## Project purpose

**Note: FasterTransformer development has transitioned to TensorRT-LLM. All developers are encouraged to leverage TensorRT-LLM to get the latest improvements on LLM Inference. The NVIDIA/FasterTransformer repo will stay up, but will not have further development.**

## Why this project is used

Transformer related optimization, including BERT, GPT

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, CMake, Python, Shell, Makefile, C, HCL
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/fastertransformer/cutlass_extensions/include/cutlass_extensions/arch/mma.h, src/fastertransformer/cutlass_extensions/include/cutlass_extensions/compute_occupancy.h, src/fastertransformer/cutlass_extensions/include/cutlass_extensions/epilogue/epilogue_quant_helper.h, src/fastertransformer/cutlass_extensions/include/cutlass_extensions/epilogue/thread/ft_fused_activations.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Known issues: - Cannot compile on tensorflow 2.10 due to undefined symbol issue.
- Known issues: - Undefined symbol errors when import the extension
- Known issues: - Please import torch first. If this has been done, it is due to the incompatible C++ ABI. You may need to check the PyTorch used during compilation and execution are the same, or you need to check how your PyTorch is compiled, or the version of your GCC, etc.
- Known issues: - Results of TensorFlow and OP would be different in decoding. This problem is caused by the accumulated log probability, and we do not avoid this problem.
- Known issues: - If encounter some problem in the custom environment, try to use the gcc/g++ 4.8 to build the project of TensorFlow op, especially for TensorFlow 1.14.

## Evidence and provenance

- README: https://github.com/NVIDIA/FasterTransformer/blob/main/README.md
- README SHA: 8dd9bb15380a32e356a212da5529326b4f642c74
- Manifests: CMakeLists.txt, 3rdparty/CMakeLists.txt, examples/CMakeLists.txt, src/CMakeLists.txt, tests/CMakeLists.txt, 3rdparty/common/CMakeLists.txt
- Sampled source files: src/fastertransformer/cutlass_extensions/include/cutlass_extensions/arch/mma.h, src/fastertransformer/cutlass_extensions/include/cutlass_extensions/compute_occupancy.h, src/fastertransformer/cutlass_extensions/include/cutlass_extensions/epilogue/epilogue_quant_helper.h, src/fastertransformer/cutlass_extensions/include/cutlass_extensions/epilogue/thread/ft_fused_activations.h
- Git tree state: captured
- Evidence fingerprint: 8be75f295052991e7608d100199e48cb925250faa3199cb17058e051dcf5f261

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
