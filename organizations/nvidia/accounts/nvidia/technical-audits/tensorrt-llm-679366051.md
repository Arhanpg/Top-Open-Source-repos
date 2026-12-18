# NVIDIA/TensorRT-LLM

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/TensorRT-LLM
- Default branch inspected: main
- Repository ID: 679366051
- Licence: NOASSERTION at repository level; root LICENSE contains Apache-2.0 material plus explicitly excluded NVIDIA Software License Agreement / AI product terms directories and third-party licences.
- Audit status: manual_reviewed
- Confidence: high for selected RPC and licence observations; not exhaustive across the large runtime.
- Manual review date: 2026-12-18

## Project purpose

TensorRT-LLM is an inference framework for LLMs and visual-generation models, combining specialized GPU kernels, serving/runtime components and a Python API for defining and optimizing model inference.

## Core features

- Python and C++ inference runtimes for NVIDIA GPU acceleration.
- Optimized transformer kernels, quantized inference and model-specific execution paths.
- Model serving and distributed orchestration components, including executor/RPC, ZeroMQ transport and worker processes.
- Multimodal payload support and tensor-transfer mechanisms documented in the wire codec, including inline, shared-memory, CUDA IPC and blob-fetch forms.

## Technology and architecture

- Python, C++, CUDA, CMake and extensive GPU/runtime dependencies.
- Current README advertises Python 3.12/3.14, CUDA 13.5 and a release-candidate 1.4.0 series; confirm the selected release matrix and supported hardware before installation.
- The selected RPCServer implementation defaults to tcp://*:5555. When that RPC server is used with the default, it binds all interfaces unless the caller supplies another address.
- The same implementation accepts an HMAC key, generates a random key if one is not supplied and uses the repository ZeroMQ queue with HMAC protection. The key must be securely shared with the intended client; HMAC is not a substitute for network access controls or key management.
- The wire codec supports complex tensor/multimodal message structures and several transport/storage representations, so callers should treat RPC peers and inbound payloads as trusted infrastructure unless additional controls are applied.

## Security and licence observations

- Do not expose a serving/executor RPC listener publicly without verifying the exact bind address, peer authentication, HMAC distribution and network policy for the deployed configuration.
- The root LICENSE identifies specific generated kernel/library/cubin directories under NVIDIA Software License Agreement and product-specific AI terms, while other code is under Apache-2.0 unless otherwise specified. Third-party components also carry separate notices. The repository should not be described as uniformly Apache-2.0.
- NVIDIA SECURITY.md directs vulnerability reports to private PSIRT channels.
- No confirmed vulnerability was established by the selected static review.

## Evidence

- [README](https://github.com/NVIDIA/TensorRT-LLM/blob/main/README.md)
- [Root licence and excluded directories](https://github.com/NVIDIA/TensorRT-LLM/blob/main/LICENSE)
- [SECURITY.md](https://github.com/NVIDIA/TensorRT-LLM/blob/main/SECURITY.md)
- [pyproject.toml](https://github.com/NVIDIA/TensorRT-LLM/blob/main/pyproject.toml)
- [RPC server](https://github.com/NVIDIA/TensorRT-LLM/blob/main/tensorrt_llm/executor/rpc/rpc_server.py)
- [ZeroMQ wire codec](https://github.com/NVIDIA/TensorRT-LLM/blob/main/tensorrt_llm/executor/zmq_wire/codec.py)

## Review boundary

Manual static review of README, licence, package manifest, security policy, RPC listener and wire codec. No GPU inference, engine build, model conversion, RPC connection, endpoint exposure, HMAC client validation, fuzzing, benchmark or penetration test was performed.
