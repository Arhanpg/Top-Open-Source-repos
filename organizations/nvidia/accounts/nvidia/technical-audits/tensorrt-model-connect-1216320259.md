# NVIDIA/TensorRT-Model-Connect

- Repository: https://github.com/NVIDIA/TensorRT-Model-Connect
- Default branch / repository ID: main / 1216320259
- Stars at review: 315
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and architecture
TensorRT-Model-Connect is a Public Preview framework for model-family-owned TensorRT builders/runtime pipelines that build supported Hugging Face or local checkpoints without intermediate ONNX export. It combines C++17/CUDA 17 runtime components with Python model-family builders and CMake.

The resolver derives metadata from config.json, model_index.json or modular_model_index.json and local file lists, then matches explicit family declarations by model type, architecture, pipeline class and required files. Ambiguous family matches are rejected; precision/quantization variants must be unique and explicitly supported or experimental. Runtime ConfigView rejects duplicate keys, unknown keys and value-kind mismatches before family-specific validation. The model/task interface documents a storage-lifetime contract for field data retained by Core.

## Compatibility and security caveats
README labels the project Public Preview/experimental and says APIs and scope may change. TensorRT, CUDA, compiler, GPU architecture and family-specific precision/quantization combinations must match the recipe. Checkpoint metadata matching is not a malware scanner or provenance validation; pin and inspect supplied model artifacts and isolate conversion environments.

No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/README.md); [LICENSE](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/LICENSE); [SECURITY.md](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/SECURITY.md); [CMake](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/CMakeLists.txt); [model-family resolver](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/core/builder/tensorrt_model_connect/model_support.py); [runtime config validation](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/core/runtime/include/trtmc/internal/config.h); [model/task interface](https://github.com/NVIDIA/TensorRT-Model-Connect/blob/main/core/runtime/include/trtmc/internal/model.h).

No TensorRT build, checkpoint conversion, model download, GPU inference, backend load, benchmark or security test was performed.
