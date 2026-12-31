# NVIDIA/ngc-container-replicator

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/ngc-container-replicator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:06:01+00:00

## Project purpose

Clones nvcr.io using the either DGX (compute.nvidia.com) or NGC (ngc.nvidia.com) API keys.

## Why this project is used

NGC Container Replicator

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, PyYAML, certifi, chardet, click, contexttimer, cookiecutter, docker, docker-pycreds, idna, requests, six, urllib3, websocket-client
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: python/nvidia_deepops/cli.py, python/entrypoint-devel.sh, python/nvidia_deepops/__init__.py, python/nvidia_deepops/docker/__init__.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/ngc-container-replicator/blob/master/README.md
- README SHA: 06f778b1933a917b50aa475d8bca9f119bfb924e
- Manifests: python/Dockerfile, python/Makefile, python/requirements.txt, python/setup.py, replicator/Dockerfile, replicator/Makefile
- Sampled source files: python/nvidia_deepops/cli.py, python/entrypoint-devel.sh, python/nvidia_deepops/__init__.py, python/nvidia_deepops/docker/__init__.py
- Git tree state: captured
- Evidence fingerprint: ecfca68ba78a690963c48f10150d743a299be75c78193d25b745ef6f7d19f42b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
