# amazon-science/FrameSelect

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/FrameSelect
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T02:04:57+00:00

## Project purpose

**One API for video frame selection: six selectors, one evaluator, one shared protocol.**

## Why this project is used

**One API for video frame selection: six selectors, one evaluator, one shared protocol.**

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, accelerate, anthropic, decord, eva-decord, huggingface_hub, numpy, open_clip_torch, openai, opencv-python-headless, pandas, scikit-learn, torch, tqdm, transformers
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: frameselect/vlm/server.py, frameselect/__init__.py, frameselect/base.py, frameselect/cache.py

## Setup and usage

- Installation: Linux, Python 3.9 to 3.12. Install PyTorch and torchvision from the same index, matching your CUDA driver (skip that line on CPU-only machines):
- Installation: python -m pip install -U pip
- Installation: pip install torch torchvision --index-url https://download.pytorch.org/whl/cu124
- Installation: git clone https://github.com/amazon-science/FrameSelect.git && cd FrameSelect
- Installation: pip install -e ".[viz]" # or ".[all]" for every extra
- Installation: Extras: viz (plots), bedrock (AWS Bedrock), mclip (multilingual text encoder), cloud (s3:// / gs:// URLs), all.
- Quickstart: import frameselect as fs
- Quickstart: sel = fs.Selector("efs", n_frames=16)

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/FrameSelect/blob/main/README.md
- README SHA: ccce2b30d7479698bb953e20211dad3f156f1cca
- Manifests: pyproject.toml
- Sampled source files: frameselect/vlm/server.py, frameselect/__init__.py, frameselect/base.py, frameselect/cache.py
- Git tree state: captured
- Evidence fingerprint: 7634ec9a7f81154cd46837f2df53ec7efced605ad12b6cf5ac0eabe274466535

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
