# Azure/Verified-Telemetry

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Verified-Telemetry
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:11:20+00:00

## Project purpose

This repository has been archived and is now read-only. It will continue to be available for viewing purposes, however caution should be used as security fixes are no longer being applied.

## Why this project is used

Azure Verified Telemetry for IoT is a state-of-the-art solution to seamlessly determine the health of the sensor in real-time.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: inc/core/currentsense/config/vt_cs_config.h, inc/core/currentsense/internal/kmeans1.h, inc/core/currentsense/internal/vt_cs_calibrate.h, inc/core/currentsense/internal/vt_cs_database.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Porting to your Platform: Verified Telemetry requires platform specific functions to be defined at the application layer and then passed to VT during initialization.
- Porting to your Platform: > * Refer to vt_device_driver.h for function declarations
- Porting to your Platform: > * Refer to vt_device_driver_template.c for a template for implementation of the platform functions.
- Porting to your Platform: > * Samples for implementation of platform functions can also be found in the Device samples.
- Porting to your Platform: The application developer will implement the following functions:
- Porting to your Platform: | Function | Implementation Requirements | FallCurve Required? |
- Porting to your Platform: | --------- | ---------------------------- | ------------------- |
- Porting to your Platform: | adc_single_init | Initialize ADC when the controller and channel are passed as arguments | REQUIRED |

## Evidence and provenance

- README: https://github.com/Azure/Verified-Telemetry/blob/main/README.md
- README SHA: 231017467953d38f910ccd585c3ba0c5750db50d
- Manifests: CMakeLists.txt, tests/CMakeLists.txt, src/core/CMakeLists.txt, tests/core/CMakeLists.txt, src/middleware/azure_rtos_middleware/CMakeLists.txt, src/middleware/freertos_middleware/CMakeLists.txt
- Sampled source files: inc/core/currentsense/config/vt_cs_config.h, inc/core/currentsense/internal/kmeans1.h, inc/core/currentsense/internal/vt_cs_calibrate.h, inc/core/currentsense/internal/vt_cs_database.h
- Git tree state: captured
- Evidence fingerprint: abc84932ed430fa15d3145136b4c1f3e2bc2f7ef2d6f8def0b2b2dc1e8798e8c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
