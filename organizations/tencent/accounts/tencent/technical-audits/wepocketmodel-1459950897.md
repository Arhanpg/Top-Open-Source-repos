# Tencent/WePocketModel

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/WePocketModel
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T10:50:22+00:00

## Project purpose

On-device AI applications rarely depend on a single capability. A personal assistant may need multimodal retrieval to find local content, generation to understand and respond, and decision making to route the next action. Deploying a separate specialist for each path duplicates vision encoders and language backbones, increasing resident memory, system complexity and the cost of keeping intelligence always available on device.

## Why this project is used

A compact, unified multimodal model family with a single shared vision–language backbone, built for on-device and in-app intelligence.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, Pillow, accelerate, faiss-cpu, fastapi, huggingface-hub, huggingface_hub, mlx, mlx-lm, mlx-vlm, numpy, peft, pillow, pillow-heif, safetensors, tensordict, tokenizers, torch, torchvision, transformers, uvicorn, verl
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demos/airgap-doc-rag/app.py, demos/airgap-doc-rag/server.py, demos/moments-grid/app.py, demos/moments-grid/web/app.js

## Setup and usage

- Quick start: Clone the repository and create a Python 3.10–3.13 environment.
- Quick start: git clone https://github.com/Tencent/WePocketModel
- Quick start: source .venv/bin/activate
- Quick start: Install the PyTorch build for your device. On NVIDIA GPUs, use the CUDA wheel index compatible with your setup. This example uses CUDA 12.8.
- Quick start: python -m pip install torch==2.10.0 torchvision==0.25.0 \
- Quick start: --index-url https://download.pytorch.org/whl/cu128
- Quick start: python -m pip install -r inference/requirements.txt
- Quick start: bash examples/gpu/generation/run.sh single_text

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/WePocketModel/blob/main/README.md
- README SHA: fbde10c7afe478e60ad5bb1d68a47f92947cf69a
- Manifests: finetune/requirements.txt, inference/requirements.txt, demos/photo-finder/requirements.txt, demos/pneumonia-assistant/requirements.txt, demos/remote-sensing-localization/requirements.txt, demos/screenshot-to-calendar/requirements.txt
- Sampled source files: demos/airgap-doc-rag/app.py, demos/airgap-doc-rag/server.py, demos/moments-grid/app.py, demos/moments-grid/web/app.js
- Git tree state: captured
- Evidence fingerprint: 22e2f1a408c72e8280db437894a1932bc44b57c5b8a59e5673399f8671ba234b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
