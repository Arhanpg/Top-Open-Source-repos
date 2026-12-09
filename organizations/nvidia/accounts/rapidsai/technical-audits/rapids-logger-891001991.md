# rapidsai/rapids-logger

- Company: NVIDIA
- Account: rapidsai
- Repository: https://github.com/rapidsai/rapids-logger
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-09T19:08:40+00:00

## Project purpose

The rapids-logger project defines an easy way to produce a project-specific logger using the excellent spdlog package. This project has two primary goals: 1. Ensure that projects wishing to provide their own logger may do so easily without needing to reimplement their own custom wrappers around spdlog. 2. Ensure that custom logger implementations based on spdlog do not leak any spdlog (or fmt) symbols, allowing the safe coexistence of different projects in the same environment even if they use different versions of spdlog.

## Why this project is used

A logging interface for RAPIDS built on spdlog

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, Shell, Python, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/logger.cpp, ci/build_conda.sh, ci/build_dynamic.sh, ci/build_static.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/rapidsai/rapids-logger/blob/main/README.md
- README SHA: 331389f76d54ec80da575b8b34ee666b0d54ed80
- Manifests: CMakeLists.txt, pyproject.toml, tests/CMakeLists.txt, python/rapids-logger/CMakeLists.txt, python/rapids-logger/pyproject.toml, tests/template/CMakeLists.txt
- Sampled source files: src/logger.cpp, ci/build_conda.sh, ci/build_dynamic.sh, ci/build_static.sh
- Git tree state: captured
- Evidence fingerprint: 45cc17cfb8a2d8195aaea5104c9d6d68f9890da625d129109d674d524c8670b1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
