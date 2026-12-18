# NVIDIA/aerial-framework

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/aerial-framework
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T08:56:24+00:00

## Project purpose

The Aerial Framework has been designed from the ground up to meet the needs of 3GPP Radio Access Networks — signal processing workloads with microsecond latency requirements. It is a single platform that unites research, testbeds, and production deployments to solve development challenges for real-time applications.

## Why this project is used

A toolchain for generating high-performance, GPU-accelerated 5G/6G pipelines from Python and a modular, real-time runtime for executing the pipelines on NVIDIA Aerial™ RAN Computer platforms.

## Core features

- ⚡ **Python → Real-time** – Prototype in Python and lower to high-performance GPU code.: ⚡ **Python → Real-time** – Prototype in Python and lower to high-performance GPU code.
  - Evidence: README.md#Features
- 🍱 **Clean separation** – Decouple signal-processing algorithm development from runtime execution.: 🍱 **Clean separation** – Decouple signal-processing algorithm development from runtime execution.
  - Evidence: README.md#Features
- 🧩 **Modular pipelines** – Compose end-to-end pipelines from compiled, executable modules.: 🧩 **Modular pipelines** – Compose end-to-end pipelines from compiled, executable modules.
  - Evidence: README.md#Features
- 🔭 **Observability built-in** – Hooks for profiling and monitoring throughout development.: 🔭 **Observability built-in** – Hooks for profiling and monitoring throughout development.
  - Evidence: README.md#Features
- 🔁 **One codebase** – Reuse components for prototyping, simulation, testing, and deployment.: 🔁 **One codebase** – Reuse components for prototyping, simulation, testing, and deployment.
  - Evidence: README.md#Features
- 🚀 **Modern toolchain** – Python 3.12+, C++20, CUDA 12.9, CMake, JAX, PyTorch, uv, ruff.: 🚀 **Modern toolchain** – Python 3.12+, C++20, CUDA 12.9, CMake, JAX, PyTorch, uv, ruff.
  - Evidence: README.md#Features
- 💻 **Developer-friendly** – Prototype on local machines and scale to live, production deployments.: 💻 **Developer-friendly** – Prototype on local machines and scale to live, production deployments.
  - Evidence: README.md#Features
- 📚 **Guided tutorials** – Jupyter notebooks ready to run in a Docker container.: 📚 **Guided tutorials** – Jupyter notebooks ready to run in a Docker container.
  - Evidence: README.md#Features
- 🤖 **Targets 5GAdv & 6G** – Ships with an example AI-native PUSCH Pipeline. More to come.: 🤖 **Targets 5GAdv & 6G** – Ships with an example AI-native PUSCH Pipeline. More to come.
  - Evidence: README.md#Features

## Technology stack

- Languages: C++, Python, CMake, Cuda, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: breathe, doc8, ipykernel, jupyter, jupyter-server, jupyterlab, jupytext, myst-parser, nbsphinx, notebook, nvidia-sphinx-theme, python-dotenv, ran, sphinx, sphinx-design, sphinxcontrib-mermaid
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ran/runtime/message_adapter/src/main.cpp, framework/log/lib/include/log/components.hpp, framework/log/lib/include/log/rt_log.hpp, framework/log/lib/include/log/rt_log_macros.hpp

## Setup and usage

- Quickstart: **Install** the Docker container, then explore and build from source:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/aerial-framework/blob/main/README.md
- README SHA: 7acb4bc48a3f3a50a82c7c6fdde44825dbcae9e4
- Manifests: CMakeLists.txt, container/Dockerfile, docs/CMakeLists.txt, docs/pyproject.toml, framework/CMakeLists.txt, ran/CMakeLists.txt
- Sampled source files: ran/runtime/message_adapter/src/main.cpp, framework/log/lib/include/log/components.hpp, framework/log/lib/include/log/rt_log.hpp, framework/log/lib/include/log/rt_log_macros.hpp
- Git tree state: captured
- Evidence fingerprint: 061eb5eab9d92c0e6553ce627d7fa469528b9bed1f35b2b92ab8fe10ad9d6b1c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
