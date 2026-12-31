# microsoft/Build26-DEM346-whats-new-in-windows-subsystem-for-linux

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Build26-DEM346-whats-new-in-windows-subsystem-for-linux
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:55:26+00:00

## Project purpose

Discover the latest features in Windows Subsystem for Linux, including WSL Containers — a new way to run containerized Linux workloads directly on Windows. See how to package Linux apps as native Windows executables, run GPU-accelerated machine learning workloads, and build containerized web apps, all powered by WSL.

## Why this project is used

Demo resources covering the latest WSL features including WSL Containers — packaging Linux apps as Windows executables, GPU-accelerated ML workloads, and containerized web apps. From Microsoft Build 2026.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Vue, Python, C#, Jupyter Notebook, JavaScript, C++, CSS, HTML, Dockerfile, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: @vitejs/plugin-vue, ascii-magic, flask, gunicorn, pillow, vite, vue, werkzeug
- Build/package tools: Docker build configuration, npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/demos/galaxycollision/server.py, src/demos/wsl-file-inspector/app.py, build-session-slides/demo/app.py, build-session-slides/src/main.js

## Setup and usage

- 🚀 Getting started: If you'd like to explore the demos from this presentation on your own:
- 🚀 Getting started: - Clone this repository
- 🚀 Getting started: - Install Windows Subsystem for Linux (WSL 2.8+) with WSL Container support (wslc)
- 🚀 Getting started: - Browse the demos in src/demos/ — each has its own README with build and run instructions:
- 🚀 Getting started: - **WSLC-Moonray** — Package a Linux renderer as a native Windows executable using the WSL Container SDK
- 🚀 Getting started: - **Herbert Stock Trader** — A WinUI 3 app streaming a containerized Linux desktop to Windows
- 🚀 Getting started: - **Kernel Vision (Triton Build Demo)** — Visualize neural network optimization inside a WSL Container with GPU support
- 🚀 Getting started: - **WSL File Inspector** — A Flask web app running Linux file analysis tools in a container

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Build26-DEM346-whats-new-in-windows-subsystem-for-linux/blob/main/README.md
- README SHA: f815a07a43b2bd496d986495efe1115313512aba
- Manifests: build-session-slides/package.json, build-session-slides/demo/requirements.txt, src/demos/galaxycollision/Dockerfile, src/demos/wsl-file-inspector/requirements.txt
- Sampled source files: src/demos/galaxycollision/server.py, src/demos/wsl-file-inspector/app.py, build-session-slides/demo/app.py, build-session-slides/src/main.js
- Git tree state: captured
- Evidence fingerprint: 4ecf2702b442d16c0fcf5165568e05dad9557575888565fe4197c909010de781

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
