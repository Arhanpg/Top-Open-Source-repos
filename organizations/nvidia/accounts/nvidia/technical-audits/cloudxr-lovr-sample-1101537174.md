# NVIDIA/cloudxr-lovr-sample

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/cloudxr-lovr-sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T08:58:35+00:00

## Project purpose

NVIDIA CloudXR™ provides seamless, high-fidelity XR streaming over any network. This plugin integrates the CloudXR™ Runtime into LÖVR, a tiny, fast, open-source framework for OpenXR applications. Use it as a reference for integrating CloudXR™ into your own OpenXR apps.

## Why this project is used

Stream your LÖVR VR applications wirelessly to supported headsets using NVIDIA CloudXR technology. This sample integrates CloudXR Runtime into LÖVR, enabling untethered VR experiences without physical cables.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Lua, Shell, C, Batchfile, CMake, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: plugins/nvidia/src/l_nvidia_cloudxr.c, plugins/nvidia/src/nvidia_cloudxr_opaque_data.c, plugins/nvidia/src/nvidia_cloudxr_opaque_data.h, plugins/nvidia/src/nvidia_cloudxr_runtime.c

## Setup and usage

- Quick Start (novice users): This is the fast path. Follow it once and you'll have the sample running. For everything else (custom LÖVR commits, alternate device profiles, custom CloudXR.js builds, etc.) see Advanced Configuration.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/cloudxr-lovr-sample/blob/main/README.md
- README SHA: 319f0cae8a65a260d69d7db3f00c9fccabb0865c
- Manifests: docker/Dockerfile, plugins/nvidia/CMakeLists.txt
- Sampled source files: plugins/nvidia/src/l_nvidia_cloudxr.c, plugins/nvidia/src/nvidia_cloudxr_opaque_data.c, plugins/nvidia/src/nvidia_cloudxr_opaque_data.h, plugins/nvidia/src/nvidia_cloudxr_runtime.c
- Git tree state: captured
- Evidence fingerprint: ebb82851f9dcd1e0541d3fc737f3f7519e9d13e6c71f6562706ee1203a586779

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
