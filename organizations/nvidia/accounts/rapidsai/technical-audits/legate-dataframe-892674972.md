# rapidsai/legate-dataframe

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/legate-dataframe
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T12:57:46+00:00

## Project purpose

A prototype of a legate-enabled version of libcudf. This is **not** a drop-in replacement of Pandas, instead it follows the more low-level API of libcudf.

## Why this project is used

Distributed cuDF on Legate

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, Cuda, Cython, Shell, CMake, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: cudf, legate, libarrow-acero, numpy, pylibcudf
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cpp/include/legate_dataframe/core/column.hpp, cpp/include/legate_dataframe/core/library.hpp, cpp/include/legate_dataframe/core/null_mask.hpp, cpp/include/legate_dataframe/core/ranges.hpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/legate-dataframe/blob/main/README.md
- README SHA: 67540765d595bffa7e93dbb990b3fb7f0deee703
- Manifests: Dockerfile, pyproject.toml, cpp/CMakeLists.txt, docs/Makefile, python/CMakeLists.txt, python/pyproject.toml
- Sampled source files: cpp/include/legate_dataframe/core/column.hpp, cpp/include/legate_dataframe/core/library.hpp, cpp/include/legate_dataframe/core/null_mask.hpp, cpp/include/legate_dataframe/core/ranges.hpp
- Git tree state: captured
- Evidence fingerprint: 5c56606eaa6edb720b33f589f4c79096d64dbfd2ed112d252c007973653e7809

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
