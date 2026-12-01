# amazon-science/MO-LightGBM

- Company: Amazon
- Account: amazon-science
- Repository: https://github.com/amazon-science/MO-LightGBM
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T23:30:01+00:00

## Project purpose

MO-LightGBM is a gradient boosting framework based on decision tree algorithms, used for multi-label learning to rank tasks. It is based on LightGBM.

## Why this project is used

MO-LightGBM is a gradient boosting framework based on decision tree algorithms, used for Multi-objective learning to rank tasks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Fortran, CMake, Python, Makefile, Jupyter Notebook, R, Cuda, Less, Starlark, NASL, Shell, HTML, SWIG, MATLAB, JavaScript, CSS, M4, Batchfile, M
- Frameworks/libraries: Unknown / not established
- Dependency names: breathe, matplotlib, seaborn
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: LightGBM/src/main.cpp, LightGBM/external_libs/eigen/bench/btl/libs/BLAS/main.cpp, LightGBM/external_libs/eigen/bench/btl/libs/blaze/main.cpp, LightGBM/external_libs/eigen/bench/btl/libs/gmm/main.cpp

## Setup and usage

- Installation: 1. Install blas and lapack,
- Installation: $brew install openblas
- Installation: 2. In Debian-based systems like Ubuntu:
- Installation: $sudo apt install libblas-dev liblapack-dev
- Installation: 3. In Red Hat systems like CentOS and Fedora:
- Installation: $sudo yum install lapack-devel blas-devel
- Installation: 2. From the scs root, build the package, install cmake if needed
- Installation: cd LightGBM/external_libs/scs/

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/amazon-science/MO-LightGBM/blob/main/README.md
- README SHA: 0817fc5732195f7e6e5ec852c23407d49aba9477
- Manifests: example/requirements.txt, LightGBM/CMakeLists.txt, LightGBM/cmake-build-debug/Makefile, LightGBM/docs/Makefile, LightGBM/docs/requirements.txt, LightGBM/python-package/setup.py
- Sampled source files: LightGBM/src/main.cpp, LightGBM/external_libs/eigen/bench/btl/libs/BLAS/main.cpp, LightGBM/external_libs/eigen/bench/btl/libs/blaze/main.cpp, LightGBM/external_libs/eigen/bench/btl/libs/gmm/main.cpp
- Git tree state: captured
- Evidence fingerprint: 86c9ead5d32b9695afa1c88766e020eb340f154d7c910f10d06a9820d4b5169c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
