# NVIDIA/nv-embedding-cache

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nv-embedding-cache
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:07:28+00:00

## Project purpose

NV Embedding Cache is a domain-specific SDK for high performance recommender systems embedding lookup. We accelerate embedding lookups with a combination of SW caches in GPU/Host memory and customized CUDA kernels. The main focus is recommender inference with embeddings that exceed the local GPU's memory capacity.

## Why this project is used

Fast hierarchical embedding cache for recommenders

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Cuda, Python, CMake, C, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: torch
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/abseil/src/abseil_flat_map_table.cpp, plugins/abseil/src/plugin.cpp, plugins/linear_file/src/batch_reader.cpp, plugins/linear_file/src/batch_reader.hpp

## Setup and usage

- Installation: git clone git@github.com:NVIDIA/nv-embedding-cache.git
- Installation: cd nv-embedding-cache
- Installation: git submodule update --init --recursive
- Installation: 2. Start the docker container:
- Installation: docker build -t nve --build-arg START_DIR=$(pwd) --build-arg UID=$(id -u) --build-arg UNAME=$(id -u -n) --build-arg GID=$(id -g) --build-arg GNAME=$(id -g -n) .
- Installation: docker run --cap-add=ALL --net=host --ipc=host --gpus all -it --rm -v $(pwd):$(pwd) nve
- Installation: 3. Build and install the Python bindings (by default in ./build)
- Installation: 4. Alternatively, build C++ sources with samples and tests

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nv-embedding-cache/blob/main/README.md
- README SHA: 2b89401607b7646d1adc7f0c6aae7204f7eef5c4
- Manifests: CMakeLists.txt, Dockerfile, pyproject.toml, setup.py, .devcontainer/Dockerfile, benchmarks/CMakeLists.txt
- Sampled source files: plugins/abseil/src/abseil_flat_map_table.cpp, plugins/abseil/src/plugin.cpp, plugins/linear_file/src/batch_reader.cpp, plugins/linear_file/src/batch_reader.hpp
- Git tree state: captured
- Evidence fingerprint: 7eef8c8fe2f5a2a1bd1a7ca4a9632e1fc07e67bd08667b3b2263e107aadb0a71

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
