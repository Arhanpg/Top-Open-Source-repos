# NVIDIA/asset-harvester

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/asset-harvester
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T09:23:49+00:00

## Project purpose

NVIDIA Asset Harvester is a generative AI model that extracts 3D Gaussian object representations directly from captured driving scenes, even from partial or obstructed views, removing manual asset creation. Each extracted asset feeds into Harmonizer for scene integration, enabling scalable data generation for autonomous vehicle simulation.

## Why this project is used

NVIDIA Asset Harvester is a generative AI model for autonomous vehicle simulation that extracts reusable 3D Gaussian assets directly from captured driving scenes, even from partial or obstructed views.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, PyYAML, numpy, tqdm
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: asset_harvester/ncore_parser/__main__.py, asset_harvester/tokengs/main.py, asset_harvester/__init__.py, asset_harvester/camera_estimator/__init__.py

## Setup and usage

- Usage: python benchmark/eval.py --output_dir /path/to/run_inference_output --eval_output_dir benchmark/eval
- Usage: See benchmark/README.md for the full list of options, input/output format, and metric descriptions.
- Usage: │ ├── camera_estimator/ # Camera pose estimator package
- Usage: │ ├── multiview_diffusion/ # SparseViewDiT package
- Usage: │ ├── ncore_parser/ # NCore parser package + CLI
- Usage: │ ├── patches/ # Compatibility patches
- Usage: │ ├── tokengs/ # TokenGS package + main.py training entry point
- Usage: │ └── utils/ # Shared utilities and CLI helpers

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/asset-harvester/blob/main/README.md
- README SHA: 333dc1773cef5df9347652a82daa00ace3192a3d
- Manifests: pyproject.toml
- Sampled source files: asset_harvester/ncore_parser/__main__.py, asset_harvester/tokengs/main.py, asset_harvester/__init__.py, asset_harvester/camera_estimator/__init__.py
- Git tree state: captured
- Evidence fingerprint: 113bae9852478341caf39a31850a0fb776d25e906d72f4063325cabcae0779e2

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
