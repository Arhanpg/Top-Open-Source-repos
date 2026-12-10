# NVIDIA/NeMo-Speech.cpp

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/NeMo-Speech.cpp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:01:23+00:00

## Project purpose

Models &nbsp;|&nbsp; Installation &nbsp;|&nbsp; Quick Start &nbsp;|&nbsp; Documentation &nbsp;|&nbsp; API Reference

## Why this project is used

NeMo-Speech.cpp is a lightweight C++ inference runtime for Speech models

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Cuda, CMake, Shell, PowerShell, C, Dockerfile, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: PyYAML, gguf, huggingface-hub, librosa, numpy, protobuf, safetensors, sentencepiece, silero-vad, torch, torchaudio, transformers
- Build/package tools: CMake configuration, Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app/main.cpp, app/bench.cpp, app/bench.h, app/bench_asr.cpp

## Setup and usage

- Installation: > **For the best performance, build natively from source.** A native build is compiled for
- Installation: > your machine. Tagged releases are cut periodically and can trail the main branch; for
- Installation: > prebuilt binaries of the latest main, pass --channel nightly (-Channel nightly on
- Installation: > Windows) to install the nightly prerelease, which is rebuilt daily. See
- Installation: Install the nemo-speech CLI for the detected platform and backend:
- Installation: On Linux or macOS, run:
- Installation: curl -fsSL https://github.com/NVIDIA/NeMo-Speech.cpp/raw/main/scripts/install.sh | sh
- Installation: Open a new shell after installation so the updated user PATH takes effect.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/NeMo-Speech.cpp/blob/main/README.md
- README SHA: fb5be89470deacd512e158c082b10145e2ee1c28
- Manifests: CMakeLists.txt, requirements.txt, app/CMakeLists.txt, docker/Dockerfile, examples/CMakeLists.txt, proto/CMakeLists.txt
- Sampled source files: app/main.cpp, app/bench.cpp, app/bench.h, app/bench_asr.cpp
- Git tree state: captured
- Evidence fingerprint: 994d4739cee522eab86eaab5476c5de1525c53ea3bc8a28a7f2a312f646212e8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
