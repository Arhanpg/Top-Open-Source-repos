# NVIDIA/nsight-perf-sdk-for-ai

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nsight-perf-sdk-for-ai
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:21:22+00:00

## Project purpose

Version: Beta Preview

## Why this project is used

Always-on, low-overhead GPU and CUDA performance tracing SDK for AI workloads. C++ client APIs, CLI tools, open data model, Perfetto export.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Compatibility: NVIDIA Nsight Perf makes these compatibility guarantees:
- Compatibility: - **CUDA forward compatibility:** An NVIDIA Nsight Perf release remains compatible with later CUDA Toolkit, runtime, and driver releases. Features introduced by a later CUDA release may require a newer NVIDIA Nsight Perf release and might not be collected or displayed by an older release.
- Compatibility: - **Service-consumer compatibility:** service-connected NvTrace consumers and the NVIDIA Nsight Perf service are compatible across SDK releases in both directions. A newer consumer can connect to an older service, and an older consumer can connect to a newer service. Cross-version use provides the features understood by the participating versions; 
- Known issues and limitations: - Each GPU can be initialized by only one NVIDIA Nsight Perf service instance at a time because GPU PM-counter and hardware-event sessions are exclusive.
- Known issues and limitations: - The nvidia-nsight-perf executable should load a CUDA user-mode driver that matches the host kernel-mode driver. Otherwise, GPU GR-context tracing may fail, resulting in incomplete GPU-event correlation or missing GPU timings for named CUDA kernels. See GPU GR-context tracing and CUDA forward compatibility for driver requirements and deployment ch
- Known issues and limitations: - Kernels that start before the observation window may not appear.
- Known issues and limitations: - NVTX start-end ranges are not supported.
- Known issues and limitations: - On the 620 driver, mixing the NVTX core push-pop APIs (nvtxRangePush*/nvtxRangePop) and the Payload Extension push-pop APIs (nvtxRangePushPayload/nvtxRangePopPayload) on the same range may cause the push-pop ranges on that thread to be traced incorrectly. Use the NVTX CUDA driver injection proxy to trace such ranges correctly. Driver versions lat

## Evidence and provenance

- README: https://github.com/NVIDIA/nsight-perf-sdk-for-ai/blob/main/README.md
- README SHA: 92fd2b3a7da9dd5628ff604d7a43fd836f624403
- Manifests: CMakeLists.txt, third_party/CMakeLists.txt, third_party/cxxopts/CMakeLists.txt, third_party/duckdb/CMakeLists.txt, third_party/flatbuffers/CMakeLists.txt, third_party/googlebenchmark/CMakeLists.txt
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: aaec5b2e91f6581572cff1e4dbf2561d2ce0416c04dd9d5e439895665292e4dc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
