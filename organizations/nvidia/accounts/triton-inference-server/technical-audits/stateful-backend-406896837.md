# triton-inference-server/stateful_backend

- Company: NVIDIA
- Account: triton-inference-server
- Repository: https://github.com/triton-inference-server/stateful_backend
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:03:33+00:00

## Project purpose

This repository contains the Stateful Backend for Triton Inference Server. You can learn more about backends in the backend repo. Ask questions or report problems in the main Triton issues page.

## Why this project is used

Triton backend for managing the model state tensors automatically in sequence batcher

## Core features

- CUDA Graph based execution support was added for ORT-TRT path only.: CUDA Graph based execution support was added for ORT-TRT path only.
  - Evidence: README.md#Additional features
- CUDA Graph capture in ORT is not thread-safe. If you have multiple model instances, each one needs to be loaded sequentially (Triton's default behavior) to capt: CUDA Graph capture in ORT is not thread-safe. If you have multiple model instances, each one needs to be loaded sequentially (Triton's default behavior) to capture the graphs sequentially.
  - Evidence: README.md#Additional features
- If you have multiple models to load in the same Triton server, you need to load them sequentially as well if more than one model is trying to utilize CUDA Graph: If you have multiple models to load in the same Triton server, you need to load them sequentially as well if more than one model is trying to utilize CUDA Graph (use --model-load-thread-count 1 when launching the server).
  - Evidence: README.md#Additional features
- Even if both of the above conditions are met, you should check ORT logs to make sure that the graph is captured correctly during model loading so that it will o: Even if both of the above conditions are met, you should check ORT logs to make sure that the graph is captured correctly during model loading so that it will only replay during inference requests.
  - Evidence: README.md#Additional features
- If ORT needs to rebuild the engine due to an input shape change, for example, it will trigger another graph capture which might **crash** the server if another : If ORT needs to rebuild the engine due to an input shape change, for example, it will trigger another graph capture which might **crash** the server if another model instance is trying to replay their own CUDA graph.
  - Evidence: README.md#Additional features
- Stateful backend can do dynamic batching along any tensor dimension. The batch dimension should be marked with -1 in the model configuration file for the input : Stateful backend can do dynamic batching along any tensor dimension. The batch dimension should be marked with -1 in the model configuration file for the input and output tensors.
  - Evidence: README.md#Additional features
- The state tensors can only have one dynamic dimension that is assumed to be the batch dimension.: The state tensors can only have one dynamic dimension that is assumed to be the batch dimension.
  - Evidence: README.md#Additional features
- The ONNX model should contain the initial values for the state tensors. CONTROL_SEQUENCE_START control input can be mapped to a boolean model input tensor: The ONNX model should contain the initial values for the state tensors. CONTROL_SEQUENCE_START control input can be mapped to a boolean model input tensor
  - Evidence: README.md#Additional features
- ort_ep model config parameter to choose the ORT backend between trt and cuda: ort_ep model config parameter to choose the ORT backend between trt and cuda
  - Evidence: README.md#Additional features
- compute_precision model config parameter to specify the precision (fp32 or fp16). fp16 is only supported for ORT trt EP.: compute_precision model config parameter to specify the precision (fp32 or fp16). fp16 is only supported for ORT trt EP.
  - Evidence: README.md#Additional features
- always_pad_to_max_batch model config parameter to specify whether the batch dimension should be padded to max batch size for model execution (set value to 1): always_pad_to_max_batch model config parameter to specify whether the batch dimension should be padded to max batch size for model execution (set value to 1)
  - Evidence: README.md#Additional features
- store_states_as_fp16 model config paramter to specify whether the internal states are stored as FP16 to reduce memory consumption (set value to 1).: store_states_as_fp16 model config paramter to specify whether the internal states are stored as FP16 to reduce memory consumption (set value to 1).
  - Evidence: README.md#Additional features
- metric_logging_frequency_seconds controls how frequently the backend logs the inference statistics. Default is 0 to disable such logs.: metric_logging_frequency_seconds controls how frequently the backend logs the inference statistics. Default is 0 to disable such logs.
  - Evidence: README.md#Additional features
- enable_trt_caching and trt_cache_dir to control the engine caching from TRT. The default values are 0 (disabled) and /tmp respectively.: enable_trt_caching and trt_cache_dir to control the engine caching from TRT. The default values are 0 (disabled) and /tmp respectively.
  - Evidence: README.md#Additional features
- logging_level controls the level of details in the backend's model runner logs. Possible values are NONE, INFO and VERBOSE. Default is INFO. Two additional para: logging_level controls the level of details in the backend's model runner logs. Possible values are NONE, INFO and VERBOSE. Default is INFO. Two additional parameters to further control some logs:
  - Evidence: README.md#Additional features

## Technology stack

- Languages: C++, Python, Cuda, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/buffers_internal.h, src/onnx_model_runner.cc, src/onnx_model_runner.h, src/request_util.cc

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: * Stateful backend only works with ONNX models
- Limitations: * All tensor dimensions except for the batch dimension is fixed for a model instance
- Limitations: * Model state reset tensor should be a boolean tensor
- Limitations: * Only oldest sequence batching strategy is supported
- Limitations: * **NOTE**: The backend cannot be loaded/unloaded repeatedly (e.g. Triton's explicit loading mode) since ORT doesn't allow destroying
- Limitations: and then re-creating Ort::Env objects. This should be mitigated once Triton is updated so that model unloading doesn't trigger the backend unloading.
- Limitations: Also, for the same reason, beware of using this backend along with any other ORT-based backend in the same Triton instance. May cause stability issues in ORT.

## Evidence and provenance

- README: https://github.com/triton-inference-server/stateful_backend/blob/main/README.md
- README SHA: 553607c6a13314bfd410096837dac1ee78070e14
- Manifests: CMakeLists.txt, client/CMakeLists.txt
- Sampled source files: src/buffers_internal.h, src/onnx_model_runner.cc, src/onnx_model_runner.h, src/request_util.cc
- Git tree state: captured
- Evidence fingerprint: ac05c14e09610624836afd9468e8f1a6bec611d7b03115897a6e80bc048a20d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
