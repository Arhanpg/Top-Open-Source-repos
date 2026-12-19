# Tencent/loli_profiler

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/loli_profiler
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:26:22+00:00

## Project purpose

LoliProfiler captures native allocations in Android applications and displays call stacks, a treemap, memory timeline, screenshots, and smaps data. The desktop GUI and headless capture CLI use the same Qt-free C++ core.

## Why this project is used

Memory instrumentation tool with CI and AI support for android app&game developers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Python, CMake, QMake, Makefile, PowerShell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: agentcli/cli.py, src/adbtools.cpp, src/appsettings.cpp, src/captureconfig.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/loli_profiler/blob/master/README.md
- README SHA: c983904d8aa688b6eac1f78f5ec2cc1afbe0f92c
- Manifests: CMakeLists.txt, Dockerfile, pyproject.toml
- Sampled source files: agentcli/cli.py, src/adbtools.cpp, src/appsettings.cpp, src/captureconfig.cpp
- Git tree state: captured
- Evidence fingerprint: c7c2ee80d1facf921246adeaef1e5db39a5314bc40d89372c67b8d75ac6a0074

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
