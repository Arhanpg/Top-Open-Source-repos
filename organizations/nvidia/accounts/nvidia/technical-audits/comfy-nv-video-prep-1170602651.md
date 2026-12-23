# NVIDIA/comfy_nv_video_prep

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/comfy_nv_video_prep
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:06:35+00:00

## Project purpose

NVIDIA Video Preparation nodes for ComfyUI — a suite of interactive tools for cropping, mask editing, segmentation, keyframe animation, and multi-layer compositing, designed for video generation pre-production workflows.

## Why this project is used

ComfyUI Node for easy video preparation making TTM use easy

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: JavaScript, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: imageio, imageio-ffmpeg, numpy, opencv-python
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: __init__.py, _archived/nodes_image_utils_FULL.py, _archived/nodes_preview_bridge_FULL.py, _archived/nodes_wan_encode.py

## Setup and usage

- Usage: Load one of the example workflows from the workflows/ directory:
- Usage: - example_basic.json — Basic interactive editor usage
- Usage: - example_compose_animate.json — Multi-layer composition and animation
- Usage: - example_with_wan.json — Integration with Wan video generation pipeline

## Limitations and caveats

- Security: - Vulnerability disclosure: SECURITY.md
- Security: - **Do not file public issues for security reports.** Report to psirt@nvidia.com.

## Evidence and provenance

- README: https://github.com/NVIDIA/comfy_nv_video_prep/blob/main/README.md
- README SHA: 228995f57d42bca6ca175c375ea16273a2f398a3
- Manifests: requirements.txt
- Sampled source files: __init__.py, _archived/nodes_image_utils_FULL.py, _archived/nodes_preview_bridge_FULL.py, _archived/nodes_wan_encode.py
- Git tree state: captured
- Evidence fingerprint: 803a8146c6ce078929e745559617068da09c8709363ba188dbd90a05251654d1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
