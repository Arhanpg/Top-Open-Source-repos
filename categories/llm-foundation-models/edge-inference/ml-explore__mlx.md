---
repository: ml-explore/mlx
url: https://github.com/ml-explore/mlx
category: llm-foundation-models
subcategory: edge-inference
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, setup.py, pyproject.toml, LICENSE and Python/C++ source layout inspected
---

# ml-explore/mlx

**GitHub:** [https://github.com/ml-explore/mlx](https://github.com/ml-explore/mlx)  
**Category:** LLM and foundation-model ecosystem / local and edge inference frameworks  
**Default branch:** `main`  
**Audit status:** Manual static review of framework documentation, build scripts and license. No MLX model, Apple device or CUDA backend was run.

## Technology stack

- **Core framework:** MLX array-computing framework designed primarily for Apple silicon by Apple machine-learning research.
- **APIs:** Python (NumPy-like), C++, C and Swift APIs; higher-level `mlx.nn` and `mlx.optimizers` APIs follow familiar PyTorch patterns.
- **Native build:** CMake and setuptools; build configuration creates separate Python frontend and backend-specific packages.
- **Execution:** Lazy array evaluation, dynamic computation graphs, automatic differentiation, vectorization and graph optimization.
- **Devices / memory:** CPU and GPU execution with a unified-memory model on supported Apple silicon hardware.
- **Distribution:** PyPI `mlx`; README documents macOS installation and separate Linux CUDA and CPU package variants.
- **License:** MIT.

## Core features

- NumPy-style tensor/array operations and neural-network building blocks.
- Composable transformations for automatic differentiation, vectorization and computation-graph optimization.
- Lazy execution: arrays are materialized when needed.
- Dynamic graph construction without recompilation solely due to changed input shapes.
- CPU and GPU execution using a unified-memory design on Apple silicon.
- APIs in Python, C++, C and Swift.
- Companion example projects demonstrate transformer language-model training, Llama text generation/LoRA fine-tuning, Stable Diffusion and Whisper speech recognition.

## Why and how it is useful

MLX is useful for researchers and developers building or running ML workloads locally on Apple silicon, where unified memory and the framework's dynamic/lazy execution model can simplify experimentation. It is a lower-level ML array framework with higher-level neural-network APIs, not a desktop chat application or model catalogue.

## Evidence and verification status

- [Upstream README](https://github.com/ml-explore/mlx/blob/main/README.md)
- [Build configuration](https://github.com/ml-explore/mlx/blob/main/pyproject.toml)
- [Python/native build script](https://github.com/ml-explore/mlx/blob/main/setup.py)
- [LICENSE](https://github.com/ml-explore/mlx/blob/main/LICENSE)
- Verified: framework API surface, lazy/dynamic execution model, CPU/GPU device statement, example task families, CMake/setuptools build approach and MIT license.
- **Hardware caveat:** MLX's primary design target is Apple silicon. The README documents Linux CUDA and CPU packages, but those are separate backends and should not be treated as identical to the Apple unified-memory implementation.
- **Build caveat:** Native CMake builds and platform-specific backend packages mean Python package availability alone does not establish support for every OS, CPU/GPU architecture or driver.
- Not verified: performance on any specific Apple device, CUDA parity, numerical behavior, throughput, or current release compatibility.
