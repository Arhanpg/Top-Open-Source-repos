# NVIDIA/Megatron-LM

- Company: NVIDIA
- GitHub account: [NVIDIA](https://github.com/NVIDIA)
- Repository: https://github.com/NVIDIA/Megatron-LM
- Default branch inspected: main
- Repository ID: 176982014
- License: Mixed/per-file licensing; GitHub metadata reports NOASSERTION. The root LICENSE states BSD-3-Clause applies unless a file carries another notice; README and pyproject metadata label Megatron Core Apache-2.0. Check file-level headers and bundled notices before redistribution.
- Audit status: manual_reviewed
- Manual review scope: current README, root LICENSE, pyproject.toml, SECURITY.md and distributed-checkpoint serialization/strategy/validation sources inspected. No install, model training, distributed run or checkpoint restore executed.
- Confidence: high for the documented architecture and selected checkpoint behavior; medium for repository-wide licensing because component/file notices differ.

## Project purpose

Megatron-LM combines reference training scripts with Megatron Core, a composable GPU-optimized library for training transformer models at scale. The core library implements advanced parallelism and mixed-precision building blocks for large-scale pretraining and post-training.

## Why this project is used

Research and engineering teams use it to train large transformer and multimodal models across multiple GPUs and nodes, with explicit controls for tensor, pipeline, data, expert and context parallelism, and with distributed checkpointing and conversion workflows.

## Core features

- **Parallelism strategies:** Tensor, pipeline, data, expert and context parallelism are described in the current README.
- **Precision support:** README lists FP16, BF16, FP8 and FP4 support across appropriate model/hardware paths.
- **Model and training reference recipes:** The repo contains preconfigured scripts and examples for training and post-training.
- **Megatron Core:** Composable transformer layers, model architectures, optimizer and checkpoint components for custom training frameworks.
- **Checkpoint interoperability:** The repository documents checkpoint conversion and distributed checkpoint functionality; serialization paths use PyTorch distributed checkpoint support.
- **Evolving project structure:** The current README states that Megatron Bridge contributions are being unified into this repository; verify current migration/version instructions before following older external links.

## Technology stack

- Languages: Python, CUDA, C++, shell and supporting build/template languages
- Core framework: PyTorch and torch.distributed.checkpoint
- Build/package: Python project metadata, setuptools, uv/pip and NVIDIA container images
- Optional acceleration: Transformer Engine, FlashInfer, FlashAttention, NVSHMEM and other CUDA-specific extras
- Distributed systems: multi-GPU/multi-node collectives and distributed checkpointing; the exact transport/runtime stack is configuration-dependent
- Compatibility: current README recommends Python 3.12+ and PyTorch 2.6.0+; optional extras have tighter hardware/platform constraints
- License: repository-wide metadata is mixed/NOASSERTION; inspect individual file notices

## Architecture and checkpoint review

The current README distinguishes the reference Megatron-LM training examples from the reusable Megatron Core library. The inspected pyproject declares PyTorch as a base dependency and groups many optional training, inference, bridge and developer dependencies. The distributed checkpoint strategy uses PyTorch distributed-checkpoint planners and filesystem readers/writers. The serialization entry point validates checkpoint structure; it offers SHA-256 manifest verification through an explicit verification option. In the inspected load path, full manifest verification is opt-in, while common checkpoint data is loaded with PyTorch's weights-only mode.

## Security and operational observations

- The root SECURITY.md routes reports to NVIDIA PSIRT/private channels rather than public issue reports.
- Treat training checkpoints and model artifacts as trusted inputs. PyTorch checkpoints can contain complex serialized structures; only load data from trusted sources and verify provenance independently.
- The inspected serialization API defaults full SHA-256 manifest verification to false. When checkpoints are created with integrity manifests and the workflow requires corruption detection, enable the integrity-verification option on load.
- A matching SHA-256 manifest detects content changes relative to that manifest; it does not establish who created the checkpoint unless the manifest itself is authenticated through a trusted channel.
- The repository contains numerous optional CUDA and accelerator dependencies. Reproduce using a pinned container, package lock and hardware/software matrix; a generic Python install does not imply the full training stack is available.
- No confirmed vulnerability was established by the selected static review.

## Limitations and caveats

- Large builds and training jobs can require substantial host RAM, GPU memory, storage bandwidth and multi-node infrastructure.
- CUDA-specific optional dependencies and wheel availability vary with OS, CPU architecture, CUDA major version and GPU architecture.
- Root LICENSE, README badge and Python package metadata do not provide one consistent single SPDX statement for every file. Respect individual third-party and file-level licensing notices.
- No build, model training, distributed test, checkpoint integrity test, model conversion, benchmark or penetration test was performed.

## Evidence and provenance

- [Upstream README](https://github.com/NVIDIA/Megatron-LM/blob/main/README.md)
- [Root LICENSE](https://github.com/NVIDIA/Megatron-LM/blob/main/LICENSE)
- [pyproject.toml](https://github.com/NVIDIA/Megatron-LM/blob/main/pyproject.toml)
- [SECURITY.md](https://github.com/NVIDIA/Megatron-LM/blob/main/SECURITY.md)
- [Distributed checkpoint strategy](https://github.com/NVIDIA/Megatron-LM/blob/main/megatron/core/dist_checkpointing/strategies/torch.py)
- [Checkpoint serialization](https://github.com/NVIDIA/Megatron-LM/blob/main/megatron/core/dist_checkpointing/serialization.py)
- [Checkpoint integrity validation](https://github.com/NVIDIA/Megatron-LM/blob/main/megatron/core/dist_checkpointing/validation.py)
- Reviewed: parallelism/precision scope, dependency groups, licence notices, checkpoint load strategy and optional integrity validation.

## Review boundary

This is a manual static review of selected upstream files, not an exhaustive review of every training, inference or serialization path. No package installation, GPU allocation, distributed job, checkpoint load/restore, numerical validation or security testing was performed.
