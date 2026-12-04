# rapidsai/legate-raft

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/legate-raft
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-04T13:01:38+00:00

## Project purpose

legate-raft is a legate-enabled version of libraft. The project is still in an experimental state and mainly contains prototype versions of naive bayes, knn, and kmeans.

## Why this project is used

Distributed RAFT on Legate

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Cuda, Python, C++, CMake, Shell, C
- Frameworks/libraries: Unknown / not established
- Dependency names: cupy-cuda12x, legate, legate-dataframe, libraft, librmm, numpy, scipy
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cpp/src/common/gpu_task_context.hpp, cpp/src/common/utils.hpp, cpp/src/legate_library.cc, cpp/src/legate_library.h

## Setup and usage

- Usage: The main exposed algorithm are currently:
- Usage: * kNN via from legate_raft.knn import run_knn
- Usage: * kmeans via from legate_raft.sklearn.cluster import KMeans working similar
- Usage: to the sklearn version.
- Usage: * naive bayes via from legate_raft.sklearn.naive_bayes import MultinomialNB
- Usage: All of these and especially any further functionality should be considered
- Usage: to be in a prototype or exploratory stage.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/legate-raft/blob/main/README.md
- README SHA: 1bc6d4d2dfb0801a295e34bf511f373a24988e51
- Manifests: CMakeLists.txt, pyproject.toml, docs/Makefile, cpp/src/CMakeLists.txt
- Sampled source files: cpp/src/common/gpu_task_context.hpp, cpp/src/common/utils.hpp, cpp/src/legate_library.cc, cpp/src/legate_library.h
- Git tree state: captured
- Evidence fingerprint: bca098826d70a479f50a28aa00a6aaa98b085bd0795bd5f178564c572470aeca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
