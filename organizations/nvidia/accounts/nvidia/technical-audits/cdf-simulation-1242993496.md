# NVIDIA/cdf-simulation

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cdf-simulation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:25:17+00:00

## Project purpose

**Package:** cdf-simulation · **Version:** 1.2.0 · **CDF authoring API:** 1.0.0 (released)

## Why this project is used

Synthetic data generation engine using NVIDIA Isaac Sim and Omniverse Replicator to render photorealistic, fully labeled PCB inspection imagery, including golden and defect boards

## Core features

- Loads local, S3, or ZIP-packaged USD scenes and board metadata.: Loads local, S3, or ZIP-packaged USD scenes and board metadata.
  - Evidence: README.md#What it does
- Configures AOI ring, Modus, dome, white, and authored USD lighting.: Configures AOI ring, Modus, dome, white, and authored USD lighting.
  - Evidence: README.md#What it does
- Generates shift, tombstone, sideflip, reverse-polarity, and missing-component: Generates shift, tombstone, sideflip, reverse-polarity, and missing-component
  - Evidence: README.md#What it does
- Varies through-hole pins and generates procedural or Surface Evolver solder,: Varies through-hole pins and generates procedural or Surface Evolver solder,
  - Evidence: README.md#What it does
- Captures RGB, segmentation, bounding boxes, and metadata over single views,: Captures RGB, segmentation, bounding boxes, and metadata over single views,
  - Evidence: README.md#What it does
- Post-processes captures into component crops, stitched images, joint ROIs,: Post-processes captures into component crops, stitched images, joint ROIs,
  - Evidence: README.md#What it does

## Technology stack

- Languages: Python, Dockerfile, Standard ML, Kit, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Pillow, PyYAML, accelerate, boto3, coacd, diffusers, huggingface-hub, ipykernel, jupyterlab, manifold3d, numpy, peft, pillow, pydantic, safetensors, scikit-image, scipy, sentencepiece, torch, torchvision, transformers, trimesh, usd-core, warp-lang
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cdf/config/__main__.py, cdf/config/cli.py, cdf/__init__.py, cdf/api_version.py

## Setup and usage

- Quick start: render a prepared board: A job is one declaration across six authoring areas (scene / appearance /
- Quick start: render a prepared board: operations / annotations / capture / postprocess) plus execution
- Quick start: render a prepared board: output, written either as versioned YAML or as Python. Both compile to the same
- Quick start: render a prepared board: JobOrderPlan, so the two are interchangeable spellings of one job. Runnable
- Quick start: render a prepared board: YAML examples live in
- Quick start: render a prepared board: pcb_aoi/config/examples/ and Python
- Quick start: render a prepared board: scripts in pcb_aoi/examples/. Several examples
- Quick start: render a prepared board: retain the declarations used during development, but their board-derived test

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cdf-simulation/blob/main/README.md
- README SHA: d66ab405ca6131b1fdb55c48972ffa959812398e
- Manifests: Dockerfile, pyproject.toml, requirements.txt, docs/tutorials/sim2real-qwen-image-edit/requirements.txt, pcb_aoi/solder_evolver/third_party/evolver/upstream/src/Makefile
- Sampled source files: cdf/config/__main__.py, cdf/config/cli.py, cdf/__init__.py, cdf/api_version.py
- Git tree state: captured
- Evidence fingerprint: 97533b54538dc7463ccdaf46dad603c98db026c17c4f4c2f403d62894e326527

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
