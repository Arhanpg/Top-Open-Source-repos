# NVIDIA/halos-outside-in-safety

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/halos-outside-in-safety
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:12:37+00:00

## Project purpose

> **Open-source on-ramp for physical AI safety.** > Built for prototyping, evaluation, and integration development — not for production use in safety-related systems without your own certified safety layer. > See SAFETY_NOTICE.md.

## Why this project is used

NVIDIA Halos Outside-In Safety Blueprint extends robot perception beyond on-board sensors by using external infrastructure cameras and AI agents to dynamically control robot behavior and perform at maximum efficiency.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, Python, C, Shell, JavaScript, Jupyter Notebook, CMake, Cuda, CSS, Dockerfile, HTML
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: safety-core/adapters/vss/mdx-client/src/main.cpp, tools/srr-debug-viewer/app.js, closed-loop-testing/comm-layer/src/comm_layer/common/__init__.py, closed-loop-testing/comm-layer/src/comm_layer/common/config.py

## Setup and usage

- Quickstart Guide: Deploy the perception backend (VSS Blueprint) first, then a Halos profile.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/halos-outside-in-safety/blob/main/README.md
- README SHA: 7ae974a64e316dde17be4ca40b0de3259e8c5df8
- Manifests: safety-core/CMakeLists.txt, closed-loop-testing/comm-layer/Dockerfile, closed-loop-testing/forklift-controller/Dockerfile, closed-loop-testing/isaac-sim/Dockerfile, safety-core/adapters/CMakeLists.txt, safety-core/components/CMakeLists.txt
- Sampled source files: safety-core/adapters/vss/mdx-client/src/main.cpp, tools/srr-debug-viewer/app.js, closed-loop-testing/comm-layer/src/comm_layer/common/__init__.py, closed-loop-testing/comm-layer/src/comm_layer/common/config.py
- Git tree state: captured
- Evidence fingerprint: 197977f451b452f047cead303447d34c2a4411b27640a6ad7ff19b8d00e33472

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
