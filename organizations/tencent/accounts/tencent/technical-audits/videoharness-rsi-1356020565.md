# Tencent/VideoHarness-RSI

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/VideoHarness-RSI
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T08:57:54+00:00

## Project purpose

**Search the executable context-construction program around a *frozen* long-video VLM.**

## Why this project is used

**Search the executable context-construction program around a *frozen* long-video VLM.**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: litellm, numpy, opencv-python-headless, pillow, pyyaml, tenacity, tqdm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/download_lvbench.py, scripts/download_mlvu.py, scripts/download_mvbench.py, scripts/download_video_mme.py

## Setup and usage

- Quick start (no GPU): git clone https://github.com/X-G-Y/vl-harness-rsi.git
- Quick start (no GPU): python -m venv .venv && source .venv/bin/activate
- Quick start (no GPU): pip install -e . # or: uv sync
- Quick start (no GPU): bash scripts/run_smoke.sh # offline pipeline on mock_niah with StubVLM

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/VideoHarness-RSI/blob/main/README.md
- README SHA: 5f8837f06c06243e1c0ca3daf80a2d6b44047b6d
- Manifests: pyproject.toml
- Sampled source files: scripts/download_lvbench.py, scripts/download_mlvu.py, scripts/download_mvbench.py, scripts/download_video_mme.py
- Git tree state: captured
- Evidence fingerprint: 2170300e0f3a99f102d4bf24b5d763bf70406db56fcc2302addf54319772519d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
