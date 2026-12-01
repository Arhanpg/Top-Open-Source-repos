# Tencent/Frankenstein

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/Frankenstein
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T19:03:09+00:00

## Project purpose

bash conda create -n frankenstein python=3.9 -y conda activate frankenstein pip install torch==2.0.1 torchvision==0.15.2 pip install -r requirements.txt

## Why this project is used

[SIGGRAPH ASIA 2024] Frankenstein: Generating Semantic-Compositional 3D Scenes in One Tri-Plane

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: accelerate, einops, huggingface_hub, matplotlib, numpy, omegaconf, open3d, pytorch_lightning, rdp, safetensors, scikit-image, tqdm, transformers, triangulator, xformers
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: diffusers/__init__.py, diffusers/configuration_utils.py, diffusers/models/__init__.py, diffusers/models/activations.py

## Setup and usage

- Installation: conda create -n frankenstein python=3.9 -y
- Installation: conda activate frankenstein
- Installation: pip install torch==2.0.1 torchvision==0.15.2
- Installation: pip install -r requirements.txt
- Installation: We slightly modify the diffusers:
- Installation: - add "num_layers_mid" to UNet2DModel in diffusers/models/unet_2d.py
- Installation: - add pipeline_ddpm_triplane.py in diffusers/pipelines/ddpm/

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/Frankenstein/blob/main/README.md
- README SHA: e3e13627d9cdda61bbff5c48482fc0c3cf28cdd2
- Manifests: requirements.txt
- Sampled source files: diffusers/__init__.py, diffusers/configuration_utils.py, diffusers/models/__init__.py, diffusers/models/activations.py
- Git tree state: captured
- Evidence fingerprint: ffc0f277106a92efce9f672777df0f379896237b38d9c324518b63e28a7b6209

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
