# NVIDIA/Model-Optimizer

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/Model-Optimizer
- Default branch inspected: main
- Repository ID: 790916393
- Licence: Apache-2.0
- Audit status: manual_reviewed
- Confidence: high for declared package requirements and selected quantization configuration paths.
- Manual review date: 2026-12-18

## Project purpose

NVIDIA Model Optimizer is a Python library for compressing and optimizing deep-learning models for downstream inference frameworks such as TensorRT-LLM, TensorRT and vLLM.

## Core features

- Post-training quantization (PTQ) and quantization-aware training (QAT).
- Pruning and neural architecture search.
- Distillation, speculative decoding and model export/interoperability.
- Calibration and mixed-precision assignment across layers and model components.
- Integrations for Hugging Face, Megatron and downstream NVIDIA inference stacks.

## Technology and architecture

- Python package with PyTorch as a central dependency, plus CUDA/C++ extensions and ONNX/export utilities.
- Current pyproject declares Python >=3.11,<3.15 and PyTorch >=2.10,<2.16.
- Platform-specific dependencies distinguish CUDA 13 Linux x86_64, CUDA 12 Windows x64 and CUDA 13 Windows ARM64 paths.
- Quantization config is a schema with an ordered list of quantizer configuration entries and a selected calibration algorithm.
- The reviewed config documentation says entries are applied in list order and later entries override earlier entries for a matching quantizer. The recommended pattern starts from a deny-all quantizer state, then enables and configures selected quantizers and appends standard exclusions.

## Limitations and caveats

- Quantization quality, calibration correctness and runtime speed are model-, dataset-, hardware- and backend-specific; published examples are not universal guarantees.
- The pyproject dependency bounds and CUDA-specific extras are relatively strict. Validate the target Python, PyTorch, OS, CUDA and GPU combination before installation.
- A bad wildcard or precedence order in quantization configuration can apply a format to more layers than intended; inspect the resolved quantizer configuration before exporting.
- No confirmed vulnerability was established by the selected static review.

## Evidence

- [README](https://github.com/NVIDIA/Model-Optimizer/blob/main/README.md)
- [Apache-2.0 LICENSE](https://github.com/NVIDIA/Model-Optimizer/blob/main/LICENSE)
- [pyproject.toml](https://github.com/NVIDIA/Model-Optimizer/blob/main/pyproject.toml)
- [Quantization algorithms](https://github.com/NVIDIA/Model-Optimizer/blob/main/modelopt/torch/quantization/algorithms.py)
- [Quantization configuration reference](https://github.com/NVIDIA/Model-Optimizer/blob/main/modelopt/torch/quantization/config.py)

## Review boundary

Manual static review of README, licence, package metadata and selected quantization algorithm/configuration files. No model quantization, calibration, QAT, pruning, export, GPU benchmark, build or security test was performed.
