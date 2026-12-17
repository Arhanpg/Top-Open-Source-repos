# NVIDIA/Stable-Diffusion-WebUI-TensorRT

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-17T19:15:37+00:00

## Project purpose

This extension enables the best performance on NVIDIA RTX GPUs for Stable Diffusion with TensorRT. You need to install the extension and generate optimized engines before using the extension. Please follow the instructions below to set everything up. Supports Stable Diffusion 1.5,2.1, SDXL, SDXL Turbo, and LCM. For SDXL and SDXL Turbo, we recommend using a GPU with 12 GB or more VRAM for best performance due to its size and computational intensity.

## Why this project is used

TensorRT Extension for Stable Diffusion Web UI

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: datastructures.py, exporter.py, install.py, model_helper.py

## Setup and usage

- Installation: Example instructions for Automatic1111:
- Installation: 1. Start the webui.bat
- Installation: 2. Select the Extensions tab and click on Install from URL
- Installation: 3. Copy the link to this repository and paste it into URL for extension's git repository

## Limitations and caveats

- Common Issues/Limitations: **HIRES FIX**: If using the hires.fix option in Automatic1111 you must build engines that match both the starting and ending resolutions. For instance, if the initial size is 512 x 512 and hires.fix upscales to 1024 x 1024, you must generate a single dynamic engine that covers the whole range.
- Common Issues/Limitations: **Resolution**: When generating images, the resolution needs to be a multiple of 64. This applies to hires.fix as well, requiring the low and high-res to be divisible by 64.
- Common Issues/Limitations: **Failing CMD arguments**:
- Common Issues/Limitations: - medvram and lowvram Have caused issues when compiling the engine.
- Common Issues/Limitations: - api Has caused the model.json to not be updated. Resulting in SD Unets not appearing after compilation.
- Common Issues/Limitations: - Failing installation or TensorRT tab not appearing in UI: This is most likely due to a failed install. To resolve this manually use this guide.

## Evidence and provenance

- README: https://github.com/NVIDIA/Stable-Diffusion-WebUI-TensorRT/blob/main/README.md
- README SHA: eacd212d2376d99079cac1055a8fb35e9f89dd55
- Manifests: none
- Sampled source files: datastructures.py, exporter.py, install.py, model_helper.py
- Git tree state: captured
- Evidence fingerprint: 8ce8caaa88f4ab1b6de8e9b91a453735306660dbfb38b88e0f32e510f29d5c04

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
