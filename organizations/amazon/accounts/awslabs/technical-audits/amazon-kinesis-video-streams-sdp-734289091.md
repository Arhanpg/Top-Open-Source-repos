# awslabs/amazon-kinesis-video-streams-sdp

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-kinesis-video-streams-sdp
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-11T11:26:56+00:00

## Project purpose

The goal of the SDP library is provide SDP Serializer and Deserializer functionalities.

## Why this project is used

The goal of the SDP library is provide SDP Serializer and Deserializer functionalities.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: source/include/sdp_config_defaults.h, source/include/sdp_data_types.h, source/include/sdp_deserializer.h, source/include/sdp_serializer.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform Prerequisites: - For running unit tests:
- Platform Prerequisites: - C99 compiler like gcc.
- Platform Prerequisites: - CMake 3.13.0 or later.
- Platform Prerequisites: - Ruby 2.0.0 or later (It is required for the CMock test framework that we use).
- Platform Prerequisites: - For running the coverage target, gcov and lcov are required.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-kinesis-video-streams-sdp/blob/main/README.md
- README SHA: b9e45aac51156597ca639862a6f011227aa9213b
- Manifests: CMakeLists.txt, test/coverity/CMakeLists.txt, test/unit-test/CMakeLists.txt
- Sampled source files: source/include/sdp_config_defaults.h, source/include/sdp_data_types.h, source/include/sdp_deserializer.h, source/include/sdp_serializer.h
- Git tree state: captured
- Evidence fingerprint: eeaaac669b631d54d0a27d14f19139c48ecab3a7145b255d0ebb0e85e70357e9

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
