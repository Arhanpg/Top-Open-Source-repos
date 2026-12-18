# Tencent/WeVisForensics

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/WeVisForensics
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T23:53:41+00:00

## Project purpose

**English** | 简体中文

## Why this project is used

WeVisForensics is a self-evolving agent for omni AI-generated video detection, where a main investigator agent calls inspector sub-agents on chosen time windows to check appearance, physics, common sense, on-screen text, and audio.

## Core features

- 🕵️ **Adaptive investigation**: the investigator calls only the inspectors a video needs, at the moments that matter, and stops as soon as the evidence is decisi: 🕵️ **Adaptive investigation**: the investigator calls only the inspectors a video needs, at the moments that matter, and stops as soon as the evidence is decisive.
  - Evidence: README.md#✨ Highlights
- 🧰 **Omni-modal inspector library**: four trained visual inspectors plus speech and speaker tools, so the same agent catches rendering artifacts, broken physics,: 🧰 **Omni-modal inspector library**: four trained visual inspectors plus speech and speaker tools, so the same agent catches rendering artifacts, broken physics, impossible events, warped text, and mismatched voices.
  - Evidence: README.md#✨ Highlights
- 🔁 **Self-evolving training (DTPO)**: the investigator and its inspectors co-evolve from shared interactions, with fast reinforcement learning for the investigat: 🔁 **Self-evolving training (DTPO)**: the investigator and its inspectors co-evolve from shared interactions, with fast reinforcement learning for the investigator and slower refinement of the inspectors.
  - Evidence: README.md#✨ Highlights
- 🏆 **State of the art**: 95.2% average accuracy across in-domain, out-of-domain, and agentic benchmarks, 9.0 points above the strongest prior detector.: 🏆 **State of the art**: 95.2% average accuracy across in-domain, out-of-domain, and agentic benchmarks, 9.0 points above the strongest prior detector.
  - Evidence: README.md#✨ Highlights

## Technology stack

- Languages: Python, Jinja, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, av, clearvoice, faster-whisper, flash-linear-attention, gradio, huggingface_hub, numpy, openai, paddleocr, paddlepaddle, peft, pillow, pyannote.audio, soundfile, spaces, torch, transformers, vllm, wevisforensics
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: demo/app.py, core/__init__.py, core/client.py, core/common.py

## Setup and usage

- Installation: git clone https://github.com/Tencent/WeVisForensics.git && cd WeVisForensics
- Installation: conda create -n wevisforensics python=3.10 -y && conda activate wevisforensics
- Installation: conda install -c conda-forge ffmpeg -y
- Installation: pip install -r requirements.txt && pip install -e .
- Installation: WeVisForensics can be deployed in three ways. The multi-GPU setup gives each inspector its own vLLM server and suits large-scale evaluation. The single-GPU setup runs everything on one card and is the easiest way to try it locally. The Transformers setup needs no vLLM and backs the Gradio demo and the Hugging Face Space.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/WeVisForensics/blob/main/README.md
- README SHA: 46550fb803d02ec6d0efdb8f029e47be185457d6
- Manifests: pyproject.toml, requirements.txt, demo/requirements.txt
- Sampled source files: demo/app.py, core/__init__.py, core/client.py, core/common.py
- Git tree state: captured
- Evidence fingerprint: d37b6ed56666642be2456f9cdadb3dfdc8e6133ea8f0a1f1ae9275f875b83fdf

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
