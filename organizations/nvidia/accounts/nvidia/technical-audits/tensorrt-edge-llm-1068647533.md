# NVIDIA/TensorRT-Edge-LLM

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/TensorRT-Edge-LLM
- Default branch inspected: main
- Repository ID: 1068647533
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Manual review date: 2026-12-18
- Confidence: high for package/configuration and selected policy contract; model performance and robot safety not independently assessed.

## Project purpose

TensorRT Edge-LLM is NVIDIA's high-performance LLM/VLM inference and model-building framework for edge and physical-AI platforms such as Jetson and RTX Spark.

## Core features

- Python model export/build workflows with C++ TensorRT inference runtimes.
- LLM and VLM serving, streaming chat and OpenAI-compatible API endpoints.
- Quantization, LoRA processing, model conversion and speculative decoding.
- Support for supported model families including GR00T N1.7 physical-AI workflows.
- Safety inference runtime with explicit initialization, operational, closed and terminal failed lifecycle states.

## Technology stack and architecture

- C++, CUDA, Python and CMake; Python project requires >=3.10 and cuda-python >=12.6,<14.
- Optional quantization and ONNX extras pin PyTorch, Transformers, Model Optimizer, ONNX and related packages to a tested matrix.
- The current README announces release 0.12.2 in December 2026, including RTX Spark Windows ARM64 native Python workflows and an experimental direct checkpoint-to-engine builder.
- Server configuration validates in-flight-batching scheduler options, including integer ranges and permitted values, before engine construction. Non-default scheduling settings are rejected unless in-flight batching is explicitly enabled.
- GR00T policy-contract source converts embodiment-specific joint/statistics metadata into action observation contracts and normalization bounds; unsupported checkpoint transforms are rejected.

## Security and operational observations

- Follow the official support matrix exactly; the CUDA/TensorRT/OS/GPU matrix is release-specific and optional dependency groups intentionally pin compatible model/export stacks.
- A validated server launch configuration reduces accidental invalid combinations but does not provide API authentication or deployment network isolation by itself; configure server binding, gateway auth and firewall rules for the actual deployment.
- A robot action normalization contract is not a functional safety certification. Validate embodiment, units, action limits, calibration and physical safety interlocks independently before connecting a real robot.
- Model checkpoints and third-party data sources require their own provenance/licensing checks; Apache-2.0 source code does not automatically grant rights to model weights.
- No confirmed vulnerability was established by this selected static review.

## Evidence and review boundary

- [README](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/LICENSE)
- [SECURITY.md](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/SECURITY.md)
- [pyproject.toml](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/pyproject.toml)
- [Inference server configuration validation](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/tensorrt_edgellm/server/config.py)
- [GR00T embodiment policy contract](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/tensorrt_edgellm/models/gr00t_n1d7/policy_contract.py)
- [Safety runtime lifecycle state](https://github.com/NVIDIA/TensorRT-Edge-LLM/blob/main/cpp/safety_inference/runtime/lifecycleState.h)

No build, engine conversion, GPU inference, model download, robot execution, accuracy/safety validation or penetration test was performed.
