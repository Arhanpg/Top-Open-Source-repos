# Tencent/FeatherCNN

- Company: Tencent
- Account: Tencent
- Repository: https://github.com/Tencent/FeatherCNN
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-01T18:46:20+00:00

## Project purpose

FeatherCNN is a high-performance lightweight CNN inference library, developed by Tencent AI Platform Department. FeatureCNN origins from our game AI project for King of Glory (Chinese: 王者荣耀), in which we aim to build a neural model for MOBA game AI and run it on mobile devices. FeatherCNN currently targets at ARM CPUs. We will extend it to cover other architecutures in the near future.

## Why this project is used

FeatherCNN is a high performance inference engine for convolutional neural networks.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, CMake, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/blob.cpp, src/blob.h, src/booster/arm/booster.cpp, src/booster/arm/caffe_interp.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Tencent/FeatherCNN/blob/master/README.md
- README SHA: 84b12204974ff2493342561a236aadd88566a582
- Manifests: CMakeLists.txt, src/CMakeLists.txt, src/booster/CMakeLists.txt, src/booster/arm/CMakeLists.txt, src/booster/avx/CMakeLists.txt
- Sampled source files: src/blob.cpp, src/blob.h, src/booster/arm/booster.cpp, src/booster/arm/caffe_interp.cpp
- Git tree state: captured
- Evidence fingerprint: c4fc74683f8a58bdaf768b95ae21f44a2c488059403e711ec58511195af1de80

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
