# NVIDIA/instant-nurec

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/instant-nurec
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:50:32+00:00

## Project purpose

NVIDIA InstantNuRec is a feed-forward neural reconstruction model for autonomous vehicle simulation that turns a multi-camera driving log into a fully simulatable 3D Gaussian scene in a single forward pass. It emits a Gaussian primitive per pixel covering geometry, appearance, and motion, renderable in real time, and its output can initialize downstream Omniverse NuRec training for higher fidelity.

## Why this project is used

InstantNuRec: Feed-Forward 3D Gaussian Reconstruction from Driving Logs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: einops, huggingface_hub, numcodecs, numpy, nvidia-ncore, pandas, pillow, point-cloud-utils, pydantic, pyyaml, scipy, shortuuid, torch, torch-scatter, torchvision, tqdm, universal-pathlib, urllib3, zarr
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: instant_nurec/cli.py, conftest.py, instant_nurec/__init__.py, instant_nurec/config_schema/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/instant-nurec/blob/main/README.md
- README SHA: e783278e33a66c2fff79a9cd0d83661fc19d8f89
- Manifests: pyproject.toml
- Sampled source files: instant_nurec/cli.py, conftest.py, instant_nurec/__init__.py, instant_nurec/config_schema/__init__.py
- Git tree state: captured
- Evidence fingerprint: e2ffe7399d6e508e2e788dd83836fee5e54035263b731134c17b6a93f1e28a8e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
