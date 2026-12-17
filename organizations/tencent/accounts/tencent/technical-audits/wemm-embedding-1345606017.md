# Tencent/WeMM-Embedding

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/WeMM-Embedding
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:27:18+00:00

## Project purpose

**WeMM-Embedding-Omni** is an omnimodal embedding model family from WeChat Vision that maps text, images, visual documents, audio, and video into a shared vector space. Built on WeMM-Video, it natively encodes videos together with their soundtracks and accepts interleaved inputs across modalities. Spanning 0.9B to 35B-A3B, the family achieves state-of-the-art performance across multimodal benchmarks, with particularly strong leads in audio and audio-visual video understanding.

## Why this project is used

WeMM-Embedding is a family of universal multimodal embedding models by the WeChat Vision Team at Tencent, supporting multimodal understanding and retrieval.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Shell, CMake, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, accelerate, av, datasets, gguf, huggingface-hub, numpy, pillow, pyyaml, qwen-vl-utils, requests, safetensors, sentence-transformers, soundfile, torch, torchcodec, torchvision, tqdm, transformers
- Build/package tools: CMake configuration, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: mmeb_v3_eval/src/__init__.py, mmeb_v3_eval/src/arguments.py, mmeb_v3_eval/src/constant/__init__.py, mmeb_v3_eval/src/constant/dataset_hf_path.py

## Setup and usage

- Quick start: The following examples use tencent/WeMM-Embedding-Omni-3B on a CUDA GPU. Replace model_id with any checkpoint from the Model Zoo (or a local directory).
- Quick start: pip install huggingface-hub
- Quick start: pip install torch torchvision torchaudio accelerate transformers==5.11.0 \
- Quick start: -r "$(hf download tencent/WeMM-Embedding-Omni-3B requirements-inference.txt)"
- Quick start: Use **transformers==5.11.0** for all five released Omni checkpoints. Their processor checks this exact version at load time. For the Sentence Transformers example, also install **sentence-transformers==5.7.0**. The examples were verified in BF16 with PyTorch 2.13.0 (CUDA 12.9).
- Quick start: For 35B-A3B across GPUs, install CUDA-compatible flash-linear-attention and causal-conv1d, pass device_map="auto" and omit .to("cuda"). The root requirements.txt is for the WeMM-Embedding (VL) 2B/4B/9B models.
- Quick start: For the GGUF runtime, see the 0.9B GGUF model card for build instructions and examples using the Python and native C++ runners.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/WeMM-Embedding/blob/main/README.md
- README SHA: c6b0bdfd61e70a65e948b4cfcd47f4ce3f04aaa4
- Manifests: Dockerfile, requirements.txt, mmeb_v3_eval/requirements.txt, runtime/gguf/CMakeLists.txt, runtime/gguf/requirements.txt
- Sampled source files: mmeb_v3_eval/src/arguments.py, mmeb_v3_eval/src/constant/dataset_hf_path.py
- Git tree state: captured
- Evidence fingerprint: d57c8b01da9a88d6b6107775f76ad269ea7f926fa62cafa333883d59e6072706

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
