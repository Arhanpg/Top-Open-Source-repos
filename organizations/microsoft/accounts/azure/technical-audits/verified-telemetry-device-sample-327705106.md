# Azure/Verified-Telemetry-Device-Sample

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Verified-Telemetry-Device-Sample
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:12:40+00:00

## Project purpose

Verified Telemetry (VT) is a state-of-the-art solution to determine the health of the sensor, i.e., working or faulty, which is consequently used to determine the quality of the sensed data. This is achieved by devising an intelligent “sensor fingerprint”, a set of unique electrical characteristics that differs between working and faulty sensors. The fingerprints can detect faults for a wide variety of off-the-shelf sensors and can be easily implemented with lightweight software code running on the IoT device. VT code is split into three repositories as described below:

## Why this project is used

This Getting Started guide is a series of tutorials that shows device developers how to start working with Verified Telemetry and Azure RTOS on popular development boards.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Assembly, HTML, CMake, PowerShell, Shell, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: MXChip/AZ3166/app/main.c, STMicroelectronics/STM32L4_L4+/app/main.c, core/lib/jsmn/jsmn.c, core/src/azure_iot_cert.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Verified-Telemetry-Device-Sample/blob/main/README.md
- README SHA: a14069cef1373639d8a18e4d1f4cc88c7f81549c
- Manifests: core/src/CMakeLists.txt, MXChip/AZ3166/CMakeLists.txt, STMicroelectronics/STM32L4_L4+/CMakeLists.txt, core/lib/jsmn/CMakeLists.txt, MXChip/AZ3166/app/CMakeLists.txt, MXChip/AZ3166/lib/CMakeLists.txt
- Sampled source files: MXChip/AZ3166/app/main.c, STMicroelectronics/STM32L4_L4+/app/main.c, core/lib/jsmn/jsmn.c, core/src/azure_iot_cert.c
- Git tree state: captured
- Evidence fingerprint: 90b7f9c55995fef390d4f02395e2fba2fa18c1b5228fefc92f3fa3fd6c74f80d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
