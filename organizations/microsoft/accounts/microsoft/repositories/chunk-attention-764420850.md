# microsoft/chunk-attention

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/chunk-attention](https://github.com/microsoft/chunk-attention)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/chunk-attention/blob/main/README.md)
- README blob SHA: a04b4c5291c70290847de0680bff8781190ee0db
- README bytes captured: 5132
- README truncated at capture limit: False
- Repository ID: 764420850
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T00:59:27+00:00

### Short excerpt (up to 300 words)

> sudo apt-get update &&

### README headings

- Chunk Attention
- Example: Integrate ChunkAttn into Production LLMs
- Build from Source
- GPU Kernel (BLAS=CUDA)
- install gcc, make and etc.
- install cuda: https://developer.nvidia.com/cuda-12-4-0-download-archive?target_os=Linux&target_arch=x86_64&Distribution=Ubuntu&target_version=22.04&target_type=runfile_local
- install pytorch
- Find your PyTorch installation path to build and install ChunkAttn
- CPU Kernel (BLAS=MKL) [Experimental]
- sudo apt install intel-oneapi-mkl-devel
- by default, MKL_LINK=dynamic, MKL_THREADING=parallel, we should change them.
- Windows
- cmake -S . -B build -DTORCH=</path/to/python>/site-packages/torch -DUSE_MKL=ON -DUSE_CUDA=OFF -DMKL_LINK=static -DMKL_THREADING=sequential
- cmake --build build --config RelWithDebInfo
- Tips
- Citation

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install gcc, make and etc.

> sudo apt-get update &&

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 143,917 |
| C++ | 97,923 |
| Cuda | 74,629 |
| CMake | 8,328 |
| C | 1,578 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- CMakeLists.txt (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: flask, furo, model-perf, mypy, numpy, pytest, sphinx, sphinx-autodoc-typehints
- cpp/CMakeLists.txt (capture: captured)
- third_party/CMakeLists.txt (capture: captured)
- cpp/chunk_attn/CMakeLists.txt (capture: captured)
- cpp/tests/CMakeLists.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 89
- Forks at capture: 17
- Last updated: 2026-06-29T15:48:05Z
- Last pushed: 2025-04-18T05:02:01Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/chunk-attention)
- [README](https://github.com/microsoft/chunk-attention/blob/main/README.md)
- [Issues](https://github.com/microsoft/chunk-attention/issues)
- [Releases](https://github.com/microsoft/chunk-attention/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
