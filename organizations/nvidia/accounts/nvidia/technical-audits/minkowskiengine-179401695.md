# NVIDIA/MinkowskiEngine

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/MinkowskiEngine
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T15:18:14+00:00

## Project purpose

[pypi-image]: https://badge.fury.io/py/MinkowskiEngine.svg [pypi-url]: https://pypi.org/project/MinkowskiEngine/ [pypi-download]: https://img.shields.io/pypi/dm/MinkowskiEngine [slack-badge]: https://img.shields.io/badge/slack-join%20chats-brightgreen [slack-url]: https://join.slack.com/t/minkowskiengine/shared_invite/zt-piq2x02a-31dOPocLt6bRqOGY3U_9Sw

## Why this project is used

Minkowski Engine is an auto-diff neural network library for high-dimensional sparse tensors

## Core features

- Unlimited high-dimensional sparse tensor support: Unlimited high-dimensional sparse tensor support
  - Evidence: README.md#Features
- All standard neural network layers (Convolution, Pooling, Broadcast, etc.): All standard neural network layers (Convolution, Pooling, Broadcast, etc.)
  - Evidence: README.md#Features
- Dynamic computation graph: Dynamic computation graph
  - Evidence: README.md#Features
- Custom kernel shapes: Custom kernel shapes
  - Evidence: README.md#Features
- Multi-GPU training: Multi-GPU training
  - Evidence: README.md#Features
- Multi-threaded kernel map: Multi-threaded kernel map
  - Evidence: README.md#Features
- Multi-threaded compilation: Multi-threaded compilation
  - Evidence: README.md#Features
- Highly-optimized GPU kernels: Highly-optimized GPU kernels
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Cuda, C++, Makefile, Dockerfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: numpy, torch
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/3rdparty/cudf/detail/nvtx/nvtx3.hpp, src/3rdparty/cudf/detail/nvtx/ranges.hpp, src/3rdparty/cudf/types.h, src/3rdparty/cudf/types.hpp

## Setup and usage

- Installation: You can install the Minkowski Engine with pip, with anaconda, or on the system directly. If you experience issues installing the package, please checkout the the installation wiki page.
- Installation: If you cannot find a relevant problem, please report the issue on the github issue page.
- Installation: - Python installation
- Installation: - Docker installation
- Quick Start: To use the Minkowski Engine, you first would need to import the engine.
- Quick Start: Then, you would need to define the network. If the data you have is not
- Quick Start: quantized, you would need to voxelize or quantize the (spatial) data into a
- Quick Start: sparse tensor. Fortunately, the Minkowski Engine provides the quantization

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/MinkowskiEngine/blob/master/README.md
- README SHA: 048588159eb474cfb511251fbf5294db35518176
- Manifests: Makefile, requirements.txt, setup.py, docker/Dockerfile, docs/Makefile, tests/cpp/setup.py
- Sampled source files: src/3rdparty/cudf/detail/nvtx/nvtx3.hpp, src/3rdparty/cudf/detail/nvtx/ranges.hpp, src/3rdparty/cudf/types.h, src/3rdparty/cudf/types.hpp
- Git tree state: captured
- Evidence fingerprint: ca0ccb7e2d83959a681ccfc1316a85020a2b967490f5286329eadece07506a6e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
