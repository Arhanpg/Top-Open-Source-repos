# awslabs/aws-greengrass-labs-webrtc

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-webrtc
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:51:53+00:00

## Project purpose

This is an application that runs on AWS IoT Greengrass v2 gateway devices as a Greengrass Component. The app receives video streams from multiple IP cameras, allowing remote viewers to watch the streams using Amazon Kinesis Video Stream WebRTC.

## Why this project is used

This is an application that runs on AWS IoT Greengrass v2 gateway devices as a Greengrass Component. The app receives video streams from multiple IP cameras, allowing remote viewers to watch the streams using Amazon Kinesis Video Stream WebRTC.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Shell, CMake, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/src/AppCommon.c, source/src/AppCredential.c, source/src/AppCredentialWrap.c, source/src/AppDataChannel.c

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform Prerequisites: - For running unit tests
- Platform Prerequisites: - **C90 compiler** like gcc
- Platform Prerequisites: - **CMake 3.13.0 or later**
- Platform Prerequisites: - **Ruby 2.0.0 or later** is additionally required for the CMock test framework (that we use).
- Platform Prerequisites: - For running the coverage target, **gcov** and **lcov** are additionally required.
- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-webrtc/blob/main/README.md
- README SHA: a8b21305ea6ae3d23c108db648dbd611ae6e35f6
- Manifests: source/CMakeLists.txt, source/test/CMakeLists.txt, source/test/unit-test/CMakeLists.txt
- Sampled source files: source/src/AppCommon.c, source/src/AppCredential.c, source/src/AppCredentialWrap.c, source/src/AppDataChannel.c
- Git tree state: captured
- Evidence fingerprint: 8724e15810baeeda7259622a9f89f24ef3e866db5c0fae5cdb10c22b3f4e6486

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
