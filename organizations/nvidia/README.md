# NVIDIA — open-source organization profile

- **GitHub account:** [NVIDIA](https://github.com/NVIDIA)
- **Company mapping:** the primary NVIDIA organization is directly verified; NVIDIA's official open-source hub also links separate project accounts documented in [Account Discovery](ACCOUNT-DISCOVERY.md).
- **Source group:** United States & Global
- **Directory status:** primary account initialized; five additional official project-linked accounts are separately mapped; company-wide inventory remains incomplete
- **Detailed README records:** 16

## Reviewed projects

| Project | Focus | What the README documents |
|---|---|---|
| [Megatron-LM](repositories/megatron-lm.md) | Model training | GPU-optimized transformer training, parallelism strategies and composable Megatron Core components |
| [TensorRT-LLM](repositories/tensorrt-llm.md) | Model inference | Specialized kernels, an efficient runtime and a Python-facing framework for LLM and visual-generation inference |

## Engineering themes

The selected projects cover two major stages of a model lifecycle:

1. **Training:** Megatron-LM and Megatron Core provide components for distributed transformer training and precision / parallelism configurations.
2. **Inference:** TensorRT-LLM focuses on optimized execution and runtime performance for supported generative models.

They are complementary examples, not interchangeable frameworks. Training and inference have different hardware, performance and operational requirements.

## Technology snapshot

The inspected READMEs identify Python, PyTorch and NVIDIA GPU systems across these projects. Megatron-LM documents TP, PP, DP, EP and CP parallelism and FP16/BF16/FP8/FP4 precision. TensorRT-LLM's inspected README badges list Python, CUDA and PyTorch version information; confirm release-specific compatibility before installation.

## Inventory status and cautions

The two repository pages are README-based summaries, not benchmark reproductions or a complete source-code audit. Reported performance claims remain attributed to upstream documentation. The full public repository inventory for NVIDIA has not yet been retrieved.

## Upstream

- [NVIDIA GitHub account](https://github.com/NVIDIA)
- [NVIDIA developer resources](https://developer.nvidia.com/)
- [NVIDIA repository index in this catalogue](repositories/README.md)


## Additional README-reviewed projects — 23 November 2026

Five additional NVIDIA project briefs have been added: Linux Open GPU Kernel Modules, nvidia-docker, DeepLearningExamples, Cosmos and TensorRT OSS. The records preserve important lifecycle and compatibility findings, including the archived/deprecated state of nvidia-docker and TensorRT 11 migration notes. See the [repository index](repositories/README.md).


## Discovery sample — 23 November 2026

[Open the saved first-page search snapshot](discovery/search-page-1-2026-11-23.json). It contains up to 100 ranked GitHub search results for this account and is not a complete public repository inventory. Full API pagination and wider official-account discovery remain necessary.


## Continued README review — 23 November 2026

1 additional README-reviewed project brief has been added to this account folder. See [the repository index](repositories/README.md). The account's complete public repository inventory and related company organizations still require full discovery and pagination.


## Additional official project accounts

NVIDIA's official [Open Source at NVIDIA hub](https://opensource.nvidia.com/llm-info/) links project accounts for Isaac ROS, Cosmos, RAPIDS, Dynamo and Triton Inference Server. The catalogue inventories these accounts separately with the `official-project-linked` status. This records a direct project link without asserting that NVIDIA legally owns every account or authored every repository within it.

See [NVIDIA Account Discovery](ACCOUNT-DISCOVERY.md) for the evidence table, representative repositories and attribution rules.


## Additional README-reviewed projects — 24 November 2026

Five additional NVIDIA project pages have been reviewed from the newly discovered official project-linked accounts: Isaac ROS Visual SLAM, Cosmos-Predict2.5, cuGraph, Dynamo and Triton Inference Server. The entries include explicit lifecycle and licensing distinctions, especially the Cosmos-Predict2.5 limited-maintenance notice and the separate source/model licences. See the [repository index](repositories/README.md) and [account discovery register](ACCOUNT-DISCOVERY.md).

## Additional technical briefs — 1 December 2026

Three additional NVIDIA project dossiers have been added:

| Project | Focus | Technical stack |
|---|---|---|
| [CUTLASS](repositories/cutlass.md) | CUDA linear algebra and GEMM kernels | C++, CUDA, Python CuTe DSL, CMake |
| [PhysicsNeMo](repositories/physicsnemo.md) | Physics and scientific ML | Python, PyTorch, Warp, NumPy, Hydra, uv, CUDA extras |
| [NVBench](repositories/nvbench.md) | CUDA kernel benchmarking | C++17, CUDA 12+, CMake, optional NVML/CUPTI |

The CUTLASS dossier preserves the licensing distinction between the GitHub metadata and the inspected CMake SPDX header. See the [repository catalogue](repositories/README.md).
