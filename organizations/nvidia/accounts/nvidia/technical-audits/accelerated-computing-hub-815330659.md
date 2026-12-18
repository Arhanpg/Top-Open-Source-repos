# NVIDIA/accelerated-computing-hub

- Repository: https://github.com/NVIDIA/accelerated-computing-hub
- Branch / ID: main / 815330659
- Licence: CC BY-NC-SA 4.0 (root repository content; non-commercial/share-alike Creative Commons terms, not unrestricted software licensing).
- Audit status: manual_reviewed
- Manual review date: 2026-12-18

## Purpose and features
Educational catalogue of GPU programming tutorials, notebooks, launchables and reference material, not one unified application or SDK. It includes CUDA C++, CUDA Python, CUDA Tile, standard parallelism, Warp, nvmath-python and accelerated Python tutorials, plus Brev/Colab launch paths and HPC/CSCS examples.

## Technology and architecture
Jupyter notebooks, Python, C++, CUDA, shell, Fortran, CMake and tutorial containers. The selected CuTe/CUDA C++ helper uses compile-time static assertions to restrict tuple elements used for tensor layout construction to integral values. CSCS documentation describes multi-architecture public GHCR images and recommends a CI commit tag for reproducible execution rather than only a mutable branch tag.

## Licence, trust and deployment caveats
The root LICENSE is CC BY-NC-SA 4.0; subfolders and third-party notebook assets require separate licence checks. Launching notebooks and containers executes code in remote GPU/HPC environments, so inspect cells, Dockerfiles, Compose definitions, package downloads and credential handling before using proprietary data or secrets. SECURITY.md directs vulnerability reports through PSIRT/private reporting. No vulnerability was confirmed by this selected static review.

## Evidence and review boundary
[README](https://github.com/NVIDIA/accelerated-computing-hub/blob/main/README.md); [LICENSE](https://github.com/NVIDIA/accelerated-computing-hub/blob/main/LICENSE); [SECURITY.md](https://github.com/NVIDIA/accelerated-computing-hub/blob/main/SECURITY.md); [CSCS guide](https://github.com/NVIDIA/accelerated-computing-hub/blob/main/docs/cscs.md); [CuTe tensor helper](https://github.com/NVIDIA/accelerated-computing-hub/blob/main/tutorials/floating-point-emulation/cpp_source/include/tensor_helpers.hpp).

No notebook, launchable, container, GPU instance, HPC job, tutorial code or benchmark was executed.
