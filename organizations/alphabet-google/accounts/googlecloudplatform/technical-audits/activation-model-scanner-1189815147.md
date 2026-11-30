# GoogleCloudPlatform/activation-model-scanner

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/activation-model-scanner
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:10:34+00:00

## Project purpose

**Verify language model safety before deployment by analyzing activation patterns.**

## Why this project is used

Verify language model safety before deployment by analyzing activation patterns

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, einops, numpy, protobuf, safetensors, sentencepiece, tiktoken, torch, transformers
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/ams/cli.py, src/ams/__init__.py, src/ams/concepts.py, src/ams/extractor.py

## Setup and usage

- Quick Start: You can install the AMS Scanner directly from PyPI, or clone the repository to install it from source:
- CLI Usage: ams scan --concepts-file /path/to/custom_concepts.json
- Python API Usage: from ams.concepts import load_concepts_from_json
- Python API Usage: custom_concepts = load_concepts_from_json("my_concepts.json")
- Python API Usage: See the Custom Safety Concepts Guide for the JSON schema and rules.

## Limitations and caveats

- Platform Requirements: AMS requires a GPU for standard operation. Scan times of 10–40 seconds quoted in the paper are based on NVIDIA A100/L4 hardware.
- Platform Requirements: | Platform | Recommended command |
- Platform Requirements: |----------|-------------------|
- Platform Requirements: | Auto-detect (Default) | ams scan |
- Platform Requirements: | Force CPU mode | ams scan --device cpu |
- Platform Requirements: | Force CUDA mode | ams scan --device cuda |
- Platform Requirements: > **Note:** By default, AMS will auto-detect if an NVIDIA GPU is available. If not (or if drivers are missing), it will automatically fall back to CPU mode (which will be significantly slower).
- Security Considerations: Scanning a model **loads** it. Treat every scan of an untrusted model as running untrusted input:

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/activation-model-scanner/blob/main/README.md
- README SHA: d06b76378b1dad79feef372e143eb4cbe48653cd
- Manifests: Makefile, pyproject.toml
- Sampled source files: src/ams/cli.py, src/ams/__init__.py, src/ams/concepts.py, src/ams/extractor.py
- Git tree state: captured
- Evidence fingerprint: b8dd0abb78a70cf90690baad88abdaa9f558251e96b9d006243bb9c8e765a887

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
