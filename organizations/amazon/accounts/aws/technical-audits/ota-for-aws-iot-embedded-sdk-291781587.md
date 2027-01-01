# aws/ota-for-aws-iot-embedded-sdk

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/ota-for-aws-iot-embedded-sdk
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-01T21:36:24+00:00

## Project purpose

This repository is archived. The contents of this repository will remain available but we will no longer provide updates or accept new contributions and pull requests. We recommend you use the new modular OTA libraries, described on the FreeRTOS.org modular OTA page, for new projects. For a complete example of how to use these libraries, see the FreeRTOS IoT reference integration for the NXP i.MX RT1060. If you have an existing project based on this library, the OTA Agent Orchestrator example is written to ease the transition.

## Why this project is used

This repository is archived. The contents of this repository will remain available but we will no longer provide updates or accept new contributions and pull requests. We recommend you use the new modular OTA libraries, described on the FreeRTOS.org modular OTA page, for new projects. For a complete example of how to use these libraries, see the FreeRTOS IoT reference integration for the NXP i.MX RT1060. If you have an existing project based on this library, the OTA Agent Orchestrator example is written to ease the transition.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Makefile, CMake, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/include/ota.h, source/include/ota_appversion32.h, source/include/ota_base64_private.h, source/include/ota_cbor_private.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Platform Prerequisites: - For building the library, **CMake 3.13.0** or later and a **C90 compiler**.
- Platform Prerequisites: - For running unit tests, **Ruby 2.0.0** or later is additionally required for
- Platform Prerequisites: the CMock test framework (that we use).
- Platform Prerequisites: - For running the coverage target, **gcov** and **lcov** are additionally

## Evidence and provenance

- README: https://github.com/aws/ota-for-aws-iot-embedded-sdk/blob/main/README.md
- README SHA: 932f0b3a962425c49497f1c6ff50eef32a5d8841
- Manifests: test/CMakeLists.txt, test/unit-test/CMakeLists.txt, test/cbmc/proofs/agentShutdownCleanup/Makefile, test/cbmc/proofs/base64Decode/Makefile, test/cbmc/proofs/buildStatusMessageReceiving/Makefile, test/cbmc/proofs/checkDataType/Makefile
- Sampled source files: source/include/ota.h, source/include/ota_appversion32.h, source/include/ota_base64_private.h, source/include/ota_cbor_private.h
- Git tree state: captured
- Evidence fingerprint: fcaea032739fb19c44cb479814211fbbf072d6c67441ab396e9b448a3fb6ebc1

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
