# NVIDIA/cuda-checkpoint

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cuda-checkpoint
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T00:48:57+00:00

## Project purpose

Checkpoint and restore functionality for CUDA is exposed through a command-line utiity called cuda-checkpoint which is available in the bin directory of this repo. This utility can be used to transparently checkpoint and restore CUDA state within a running Linux process, and can be combined with CRIU (described below) to fully checkpoint CUDA applications.

## Why this project is used

CUDA checkpoint and restore utility

## Core features

- cuIpcGetMemHandle-based CUDA IPC support: cuIpcGetMemHandle-based CUDA IPC support
  - Evidence: README.md#610 Features
- by launching the application with cuda-checkpoint --launch-job directly or: by launching the application with cuda-checkpoint --launch-job directly or
  - Evidence: README.md#610 Features
- by copying the file created by cuda-checkpoint and pointing CUDA_CHECKPOINT_JOB_FILE to that copy.: by copying the file created by cuda-checkpoint and pointing CUDA_CHECKPOINT_JOB_FILE to that copy.
  - Evidence: README.md#610 Features
- Support for ARM CPUs: Support for ARM CPUs
  - Evidence: README.md#595 Features
- GPU migration: GPU migration
  - Evidence: README.md#580 Features
- Container partial passthrough support (also present in some 575 drivers): Container partial passthrough support (also present in some 575 drivers)
  - Evidence: README.md#580 Features
- integration with CRIU 4.0 or higher, providing process tree support: integration with CRIU 4.0 or higher, providing process tree support
  - Evidence: README.md#570 Features
- CUDA Driver interfaces at feature parity with the cuda-checkpoint utility: CUDA Driver interfaces at feature parity with the cuda-checkpoint utility
  - Evidence: README.md#570 Features
- a separate lock command which can take a timeout to avoid deadlocks: a separate lock command which can take a timeout to avoid deadlocks
  - Evidence: README.md#570 Features
- does not support UVM memory or IPC memory created with cuMemExportToShareableHandle(),: does not support UVM memory or IPC memory created with cuMemExportToShareableHandle(),
  - Evidence: README.md#Functionality
- waits for already-submitted CUDA work to finish before completing a checkpoint,: waits for already-submitted CUDA work to finish before completing a checkpoint,
  - Evidence: README.md#Functionality
- does not attempt to keep the process in a good state if an error (such as the presence of a UVM allocation) is encountered during checkpoint or restore.: does not attempt to keep the process in a good state if an error (such as the presence of a UVM allocation) is encountered during checkpoint or restore.
  - Evidence: README.md#Functionality

## Technology stack

- Languages: C, Cuda, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/example.sh, src/r570-features.c, src/r580-migration-api.c, src/r580-migration-cli.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cuda-checkpoint/blob/main/README.md
- README SHA: a5f1bc326e24721d20905c423462160e64674387
- Manifests: none
- Sampled source files: src/example.sh, src/r570-features.c, src/r580-migration-api.c, src/r580-migration-cli.c
- Git tree state: captured
- Evidence fingerprint: 0aad24504aa4ea7853e178327acad320195e1523a8bfdde570cd56f85c24d640

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
