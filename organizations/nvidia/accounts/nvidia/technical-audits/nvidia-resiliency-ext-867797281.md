# NVIDIA/nvidia-resiliency-ext

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-resiliency-ext
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:37:12+00:00

## Project purpose

The NVIDIA Resiliency Extension (NVRx) integrates multiple resiliency-focused solutions for PyTorch-based workloads. Users can modularly integrate NVRx capabilities into their own infrastructure to maximize AI training productivity at scale. NVRx maximizes goodput by enabling system-wide health checks, quickly detecting faults at runtime and resuming training automatically. NVRx minimizes loss of work by enabling fast and frequent checkpointing.

## Why this project is used

NVIDIA Resiliency Extension is a python package for framework developers and users to implement fault-tolerant features. It improves the effective training time by minimizing the downtime due to failures and interruptions.

## Core features

- **Fault Tolerance**: **Fault Tolerance**
  - Evidence: README.md#Core Components and Capabilities
- Section-based hang detection and coordinated worker restarts within a running job.: Section-based hang detection and coordinated worker restarts within a running job.
  - Evidence: README.md#Core Components and Capabilities
- Megatron GPT recovery walkthrough with fixed CLI timeouts and NVRx-backed async checkpoints.: Megatron GPT recovery walkthrough with fixed CLI timeouts and NVRx-backed async checkpoints.
  - Evidence: README.md#Core Components and Capabilities
- Small DDP example with section monitoring and synchronous PyTorch checkpoints.: Small DDP example with section monitoring and synchronous PyTorch checkpoints.
  - Evidence: README.md#Core Components and Capabilities
- **Async Checkpointing**: **Async Checkpointing**
  - Evidence: README.md#Core Components and Capabilities
- Providing an efficient framework for asynchronous checkpointing.: Providing an efficient framework for asynchronous checkpointing.
  - Evidence: README.md#Core Components and Capabilities
- **Local Checkpointing**: **Local Checkpointing**
  - Evidence: README.md#Core Components and Capabilities
- Providing an efficient framework for local checkpointing.: Providing an efficient framework for local checkpointing.
  - Evidence: README.md#Core Components and Capabilities
- **Straggler Detection**: **Straggler Detection**
  - Evidence: README.md#Core Components and Capabilities
- Comparing wall-clock timings of training sections across ranks and against each rank’s history.: Comparing wall-clock timings of training sections across ranks and against each rank’s history.
  - Evidence: README.md#Core Components and Capabilities
- Identifying slower ranks that may impede overall training efficiency.: Identifying slower ranks that may impede overall training efficiency.
  - Evidence: README.md#Core Components and Capabilities

## Technology stack

- Languages: Python, Shell, C++, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: defusedxml, fastapi, grpcio, grpcio-tools, httpx, mcp, multi-storage-client, myst-parser, nemo-lens, numpy, nvidia-ml-py, opentelemetry-api, packaging, protobuf, psutil, pydantic, pydantic-settings, pyjwt, setproctitle, slack-bolt, slack-sdk, slowapi, sphinx, sphinx-copybutton, sphinx-rtd-theme, sphinxcontrib-napoleon, torch, typing-extensions, uvicorn
- Build/package tools: Docker build configuration, Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/nvidia_resiliency_ext/attribution/restart_agent/cli.py, src/nvidia_resiliency_ext/services/attrsvc/__main__.py, src/nvidia_resiliency_ext/services/attrsvc/app.py, src/nvidia_resiliency_ext/services/smonsvc/__main__.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform Support: | Category | Supported Versions / Requirements |
- Platform Support: |----------------------|----------------------------------------------------------------------------|
- Platform Support: | Architecture | x86_64, arm64 |
- Platform Support: | Operating System | Ubuntu 22.04, 24.04 |
- Platform Support: | Python Version | >= 3.11 (release wheels and CI: 3.12, 3.14) |
- Platform Support: | PyTorch Version | >= 2.9.0 |
- Platform Support: | CUDA & CUDA Toolkit | >= 12.8 |
- Platform Support: | NVML Driver | >= 535 (570 required for GPU health check) |

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-resiliency-ext/blob/main/README.md
- README SHA: 3f91a2573d5acaf79281c39f05e61dd2f0af2fbc
- Manifests: pyproject.toml, docs/Makefile, docs/requirements.txt, services/attrsvc/deploy/Dockerfile, services/attrsvc/deploy/requirements.txt, examples/fault_tolerance/deployment/k8s/Dockerfile
- Sampled source files: src/nvidia_resiliency_ext/attribution/restart_agent/cli.py, src/nvidia_resiliency_ext/services/attrsvc/__main__.py, src/nvidia_resiliency_ext/services/attrsvc/app.py, src/nvidia_resiliency_ext/services/smonsvc/__main__.py
- Git tree state: captured
- Evidence fingerprint: 6dd4ed233e6d301be9798b17bf0b14e34f4ed83e28e0cd7a30cb8235a90c6422

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
