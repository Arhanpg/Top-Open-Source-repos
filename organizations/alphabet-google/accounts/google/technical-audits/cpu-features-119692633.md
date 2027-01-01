# google/cpu_features

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/cpu_features
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T10:05:12+00:00

## Project purpose

A cross-platform C library to retrieve CPU features (such as available instructions) at runtime.

## Why this project is used

A cross platform C99 library to get cpu features at runtime.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, CMake, Shell, Makefile, Starlark, Zig, D, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmake/ci/sample/main.cpp, src/filesystem.c, src/hwcaps.c, src/hwcaps_freebsd_or_openbsd.c

## Setup and usage

- Quickstart: - Run list_cpu_features
- Quickstart: cmake -S. -Bbuild -DBUILD_TESTING=OFF -DCMAKE_BUILD_TYPE=Release
- Quickstart: cmake --build build --config Release -j
- Quickstart: ./build/list_cpu_features --json
- Quickstart: _Note_: Use --target ALL_BUILD on the second line for Visual Studio and XCode.
- Quickstart: cmake -S. -Bbuild -DBUILD_TESTING=ON -DCMAKE_BUILD_TYPE=Debug
- Quickstart: cmake --build build --config Debug -j
- Quickstart: cmake --build build --config Debug --target test

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/cpu_features/blob/main/README.md
- README SHA: ddaa53592fe7cb0b2334a4178dbc93b16a6d5959
- Manifests: CMakeLists.txt, ndk_compat/CMakeLists.txt, test/CMakeLists.txt, .github/workflows/Dockerfile, bazel/ci/Makefile, cmake/ci/Makefile
- Sampled source files: cmake/ci/sample/main.cpp, src/filesystem.c, src/hwcaps.c, src/hwcaps_freebsd_or_openbsd.c
- Git tree state: captured
- Evidence fingerprint: 52419f29b726c1b6b324a7e9781c498f532894d4e27fad44b61ae9c61e4e820e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
