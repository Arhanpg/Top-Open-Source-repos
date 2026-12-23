# NVIDIA/cosmos-curator

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cosmos-curator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T09:22:23+00:00

## Project purpose

A toolkit for curating physical AI training data.

## Why this project is used

Cosmos Curator is a toolkit for curating physical AI training data.

## Core features

- **Video Processing**: Efficient video splitting, annotation, filtering, deduplication, and dataset generation: **Video Processing**: Efficient video splitting, annotation, filtering, deduplication, and dataset generation
  - Evidence: README.md#Features
- **AI-Powered Analysis**: Advanced video analysis using multiple model families: **AI-Powered Analysis**: Advanced video analysis using multiple model families
  - Evidence: README.md#Features
- **Distributed Computing**: Scalable processing with Ray Data; existing pipelines also use Cosmos-Xenna: **Distributed Computing**: Scalable processing with Ray Data; existing pipelines also use Cosmos-Xenna
  - Evidence: README.md#Features
- **Cloud Integration**: Support for various platforms: **Cloud Integration**: Support for various platforms
  - Evidence: README.md#Features
- **Pipeline System**: Modular and extensible pipeline architecture: **Pipeline System**: Modular and extensible pipeline architecture
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Shell, Jinja, Go Template, JavaScript, CSS, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: attrs, click, fabric, foxglove-schemas-protobuf, huggingface_hub, jinja2, loguru, mcap, multidict, ngcsdk, numpy, protobuf, psutil, pyarrow, pydantic, pyopenssl, pyyaml, requests, rich, tomli, tqdm, typer, urllib3
- Build/package tools: Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cosmos_curator/client/cli.py, cosmos_curator/client/slurm_cli/managed_ray/cli.py, cosmos_curator/pipelines/video/split_comparison/cli.py, cosmos_curator/core/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cosmos-curator/blob/main/README.md
- README SHA: 94b23e239d8c7319ac2657169f8f0af3cda1680c
- Manifests: pyproject.toml, setup.py, cosmos_curator/next/recipes/multimodal_split/setup.py
- Sampled source files: cosmos_curator/client/cli.py, cosmos_curator/client/slurm_cli/managed_ray/cli.py, cosmos_curator/pipelines/video/split_comparison/cli.py, cosmos_curator/core/__init__.py
- Git tree state: captured
- Evidence fingerprint: 102b1b939f0aa54f9e12c2776ae5d58c091da6331d6d1b355a79a791628c8417

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
