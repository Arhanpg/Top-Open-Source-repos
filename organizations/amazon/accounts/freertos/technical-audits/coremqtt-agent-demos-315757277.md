# FreeRTOS/coreMQTT-Agent-Demos

- Company: Amazon
- Account: freertos
- Repository: https://github.com/FreeRTOS/coreMQTT-Agent-Demos
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T02:00:58+00:00

## Project purpose

This repository demonstrates examples of using AWS IoT Device Shadow, Device Defender, and OTA from multiple threads. It uses FreeRTOS and the coreMQTT Agent library, an extension on top of coreMQTT that provides MQTT APIs with thread safety. The examples here share a single MQTT connection amongst multiple concurrent tasks, without requiring the management of any synchronization primitives from the application.

## Why this project is used

Demonstrates use of coreMQTT-Agent for simple MQTT connection sharing among different threads of execution.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Python, templ, Makefile, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/main.c, lib/AWS/ota-pal/Win32/ota_pal.c, lib/AWS/ota-pal/Win32/ota_pal.h, lib/AWS/tools/aws_config_offline/demo_config_generator.py

## Setup and usage

- Getting started: The documentation page for this repository contains information on the MQTT agent and the contained demo project. There is also a supplemental documentation page that describes how to run an Over-the-Air (OTA) update agent as one of the RTOS tasks that share the same MQTT connection.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/FreeRTOS/coreMQTT-Agent-Demos/blob/main/README.md
- README SHA: aa33ac127d15f75cce6c84077e4fdf36f13b0527
- Manifests: build/Cortex-M3_MPS2_QEMU_GCC/Makefile
- Sampled source files: source/main.c, lib/AWS/ota-pal/Win32/ota_pal.c, lib/AWS/ota-pal/Win32/ota_pal.h, lib/AWS/tools/aws_config_offline/demo_config_generator.py
- Git tree state: captured
- Evidence fingerprint: 29a8e3ab2c6fb6764dda4e363f46a32a33a9631119d0afe134188b6ccf678e4d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
