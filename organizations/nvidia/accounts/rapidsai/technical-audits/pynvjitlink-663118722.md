# rapidsai/pynvjitlink

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/pynvjitlink
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-06T02:10:17+00:00

## Project purpose

> [!IMPORTANT] > The final release of this project was v0.7.0. > Similar functionality is available in cuda.core, and for numba-cuda>=0.16, > numba-cuda automatically detects and enables nvjitlink when needed and available with no explicit configuration. > See https://docs.rapids.ai/notices/rsn0052/ for details.

## Why this project is used

Python bindings for the nvjitlink library

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, C++, Shell, Makefile, CMake, Cuda
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .ycm_extra_conf.py, ci/build_conda.sh, ci/build_wheel.sh, ci/check_style.sh

## Setup and usage

- Installation with pip: pip install pynvjitlink-cu12
- Installation from source: python -m pip install .
- Installation from source: python -m pip install -e .
- Installation from source: for an editable install.
- Installation with Conda: conda install -c rapidsai pynvjitlink

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/pynvjitlink/blob/main/README.md
- README SHA: 86c0b38c656ae325b4fa44e77ccad986af2383ec
- Manifests: CMakeLists.txt, pyproject.toml, test_binary_generation/Makefile
- Sampled source files: .ycm_extra_conf.py, ci/build_conda.sh, ci/build_wheel.sh, ci/check_style.sh
- Git tree state: captured
- Evidence fingerprint: b515be3191d2ceb56db345939522e4a12662c32dfb3c9d1ff97b1c9d79e16bf0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
