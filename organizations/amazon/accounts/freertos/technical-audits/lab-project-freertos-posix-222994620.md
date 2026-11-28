# FreeRTOS/Lab-Project-FreeRTOS-POSIX

- Company: Amazon
- Account: freertos
- Repository: https://github.com/FreeRTOS/Lab-Project-FreeRTOS-POSIX
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-28T21:01:53+00:00

## Project purpose

The Portable Operating System Interface (POSIX) is a family of standards specified by the IEEE Computer Society for maintaining compatibility between operating systems. FreeRTOS+POSIX implements *a small subset* of the POSIX threading API. This subset allows application developers familiar with POSIX API to develop a FreeRTOS application using POSIX like threading primitives. FreeRTOS+POSIX does not implement more than 80% of the POSIX API. Therefore, an existing POSIX compliant application or a POSIX compliant library cannot be ported to run on FreeRTOS Kernel using only this wrapper.

## Why this project is used

This repository contains FreeRTOS+POSIX source code, which could be consumed as a submodule.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX.h, FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX_internal.h, FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX_types.h, FreeRTOS-Plus-POSIX/include/portable/espressif/esp32_devkitc_esp_wrover_kit/FreeRTOS_POSIX_portable.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/FreeRTOS/Lab-Project-FreeRTOS-POSIX/blob/main/README.md
- README SHA: be6b57b063210c7c8d952d9a530272b4de110afe
- Manifests: test/posix_build_test/CMakeLists.txt
- Sampled source files: FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX.h, FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX_internal.h, FreeRTOS-Plus-POSIX/include/FreeRTOS_POSIX_types.h, FreeRTOS-Plus-POSIX/include/portable/espressif/esp32_devkitc_esp_wrover_kit/FreeRTOS_POSIX_portable.h
- Git tree state: captured
- Evidence fingerprint: 48edc9ce714e5bab17022c033511c0091e524fd7bced5c8cc983ba9f8436695c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
