# NVIDIA/gpu-admin-tools

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/gpu-admin-tools
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:56:59+00:00

## Project purpose

This utility is used for various configuration including the Confidential Computing (CC) and Bare Metal Secure AI (BMSAI) modes of supported GPUs as well as some debug/test tasks. It is designed to be run as a privileged python3 command.

## Why this project is used

GPU Admin Tools. Includes Confidential Computing controls for H100, and other functionality

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cli/main.py, cli/__init__.py, cli/core.py, cli/no_device.py

## Setup and usage

- Usage: sudo python3 nvidia_gpu_tools.py --help
- Usage: NVIDIA GPU Tools version v2025.03.26o
- Usage: Command line arguments: ['nvidia_gpu_tools.py', '--help']
- Usage: usage: nvidia_gpu_tools.py [-h] [--devices DEVICES] [--gpu GPU]
- Usage: [--gpu-bdf GPU_BDF] [--gpu-name GPU_NAME]
- Usage: [--log {debug,info,warning,error,critical}]
- Usage: [--mmio-access-type {devmem,sysfs,mods,vfio}]
- Usage: [--recover-broken-gpu]

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/gpu-admin-tools/blob/main/README.md
- README SHA: 64461e2e58360194568926ac07e8f8b605695547
- Manifests: none
- Sampled source files: cli/main.py, cli/__init__.py, cli/core.py, cli/no_device.py
- Git tree state: captured
- Evidence fingerprint: b9266d85296c60d5e054b4ee8d941340edd8e9368a9c081f7de91187355dce1c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
