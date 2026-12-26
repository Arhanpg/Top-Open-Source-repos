# NVIDIA/ipyparaview

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/ipyparaview
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:12:55+00:00

## Project purpose

Learn more at: https://developer.nvidia.com/gtc/2020/video/s22111

## Why this project is used

iPython widget for server-side ParaView rendering in Jupyter.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Jupyter Notebook, Python, JavaScript, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: @jupyter-widgets/base, lodash, rimraf, webpack
- Build/package tools: Docker build configuration, npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: js/lib/index.js, js/lib/embed.js, js/lib/extension.js, js/lib/labplugin.js

## Setup and usage

- Installation: There are two ways to install ipyparaview, both of which rely on pip. The lightweight method is to point pip at the GitHub repo, and then enable the notebook extension (note: this will not enable the extension for Jupyter lab). The more fully-featured method is to download a copy of the source code and install from the local version. We typically r
- Fully-featured local source installation: $ git clone https://github.com/NVIDIA/ipyparaview.git
- Fully-featured local source installation (with conda): $ git clone https://github.com/NVIDIA/ipyparaview.git
- Fully-featured local source installation (with conda): $ jupyter nbextension install --py --symlink --sys-prefix ipyparaview
- Fully-featured local source installation (with conda): $ jupyter nbextension enable --py --sys-prefix ipyparaview
- Fully-featured local source installation (with conda): $ jupyter labextension install js

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/ipyparaview/blob/master/README.md
- README SHA: e0f741635a287b370eae27b983434b9acb8b77c0
- Manifests: Dockerfile, setup.py, js/package.json
- Sampled source files: js/lib/index.js, js/lib/embed.js, js/lib/extension.js, js/lib/labplugin.js
- Git tree state: captured
- Evidence fingerprint: bb1eaab30cbad18d7d0ac8a7c715f121b8c3d95f6f4441c803f7c2bee0aa97b0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
