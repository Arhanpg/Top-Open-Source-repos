# NVIDIA/gpu_affinity

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gpu_affinity
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:05:23+00:00

## Project purpose

GPU Affinity is a package to automatically set the CPU process affinity to match the hardware architecture on a given platform. Setting the proper affinity usually improves and stabilizes the performance of deep learning workloads.

## Why this project is used

GPU Affinity is a package to automatically set the CPU process affinity to match the hardware architecture on a given platform

## Core features

- respects restrictions set by external environment (e.g. from taskset or: respects restrictions set by external environment (e.g. from taskset or
  - Evidence: README.md#Features
- correctly handles hyperthreading siblings: correctly handles hyperthreading siblings
  - Evidence: README.md#Features
- supports nvml scope modes (NUMA and SOCKET): supports nvml scope modes (NUMA and SOCKET)
  - Evidence: README.md#Features
- multiple affinity mapping modes, default arguments tuned for training: multiple affinity mapping modes, default arguments tuned for training
  - Evidence: README.md#Features
- automatically sets "balanced" affinity (an equal number of physical CPU cores: automatically sets "balanced" affinity (an equal number of physical CPU cores
  - Evidence: README.md#Features
- supports device reordering with CUDA_VISIBLE_DEVICES environment variable: supports device reordering with CUDA_VISIBLE_DEVICES environment variable
  - Evidence: README.md#Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: pynvml
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: gpu_affinity/__init__.py, gpu_affinity/gpu_affinity.py, setup.py

## Setup and usage

- Manual installation: git clone https://github.com/NVIDIA/gpu_affinity
- Usage: Install the package and call gpu_affinity.set_affinity(gpu_id,
- Usage: nproc_per_node) function at the beginning of the main() function, right
- Usage: after command-line arguments were parsed, and before any function which performs
- Usage: significant compute or creates a CUDA context.
- Usage: Warning: gpu_affinity.set_affinity() should be called once in every process
- Usage: using GPUs. Calling gpu_affinity.set_affinity() more than once per process
- Usage: may result in errors or a suboptimal affinity setting.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gpu_affinity/blob/main/README.md
- README SHA: da5c98bf660e1cb99bed0b2a4602263b49acb71d
- Manifests: pyproject.toml, requirements.txt, setup.py
- Sampled source files: gpu_affinity/__init__.py, gpu_affinity/gpu_affinity.py, setup.py
- Git tree state: captured
- Evidence fingerprint: 0ade41e2b10ec2b6e826301e0441692e14af71387d3226b383cbee09ac811f2d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
