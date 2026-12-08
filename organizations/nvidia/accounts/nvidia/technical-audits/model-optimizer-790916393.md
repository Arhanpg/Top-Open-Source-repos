# NVIDIA/Model-Optimizer

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Model-Optimizer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:59:36+00:00

## Project purpose

Documentation | Roadmap | Announcement Blogs

## Why this project is used

A unified library of SOTA model optimization techniques like quantization, distillation, pruning, neural architecture search, speculative decoding, etc. It compresses deep learning models for downstream deployment frameworks like TensorRT-LLM, TensorRT, vLLM, etc. to optimize inference speed.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Cuda, Jinja, C++, Standard ML, Jupyter Notebook, C
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, compressed-tensors, fire, flash-attn, kernels, mlflow-skinny, ninja, numpy, nvidia-ml-py, nvtx, omegaconf, opencv-python, packaging, psutil, pulp, pyarrow, pydantic, regex, rich, safetensors, scipy, setuptools, torch, torchao, torchvision, tqdm, trackio, transformers_stream_generator, trl, zstandard
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: modelopt/onnx/autocast/__main__.py, modelopt/onnx/graph_surgery/__main__.py, modelopt/onnx/quantization/__main__.py, modelopt/onnx/quantization/autotune/__main__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/Model-Optimizer/blob/main/README.md
- README SHA: b15c2cc1f098d85ac7abbd1cb2f3912590eb1525
- Manifests: pyproject.toml, examples/cnn_qat/requirements.txt, examples/diffusers/requirements.txt, examples/gpt-oss/requirements.txt, examples/hf_ptq/requirements.txt, examples/llm_distill/requirements.txt
- Sampled source files: modelopt/onnx/autocast/__main__.py, modelopt/onnx/graph_surgery/__main__.py, modelopt/onnx/quantization/__main__.py, modelopt/onnx/quantization/autotune/__main__.py
- Git tree state: captured
- Evidence fingerprint: 78ddf39f3c78a3491e6d7391afa9c828be09e9264fea2ea3e2142c2d337c1613

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
