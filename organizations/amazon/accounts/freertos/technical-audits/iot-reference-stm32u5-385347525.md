# FreeRTOS/iot-reference-stm32u5

- Company: Amazon
- Account: freertos
- Repository: https://github.com/FreeRTOS/iot-reference-stm32u5
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:12:18+00:00

## Project purpose

This project demonstrates how to integrate modular FreeRTOS kernel and libraries with hardware enforced security to build more secure updatable cloud connected applications. The project is pre-configured to run on the STM32U585 IoT Discovery Kit which includes an kit which includes an STM32U5 microcontroller.

## Why this project is used

This project demonstrates how to integrate modular FreeRTOS kernel and libraries with hardware enforced security to build more secure updatable cloud connected applications. The project is pre-configured to run on the STM32U585 IoT Discovery Kit which includes an kit which includes an STM32U5 microcontroller.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Python, Makefile, Assembly, Shell, Linker Script, Batchfile
- Frameworks/libraries: Unknown / not established
- Dependency names: black, boto3, botocore, cbor2, click, cryptography, imgtool, jinja2, pre-commit, pyasn1, pyserial, pyyaml, requests
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Common/app/defender/defender_task.c, Common/app/defender/metrics_collector.h, Common/app/defender/metrics_collector_lwip.c, Common/app/env_sensor_publish.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/FreeRTOS/iot-reference-stm32u5/blob/main/README.md
- README SHA: 0edb19c1eb4fc16f860283193aa84fb89a8fd3bf
- Manifests: pyproject.toml, tools/requirements.txt
- Sampled source files: Common/app/defender/defender_task.c, Common/app/defender/metrics_collector.h, Common/app/defender/metrics_collector_lwip.c, Common/app/env_sensor_publish.c
- Git tree state: captured
- Evidence fingerprint: c2eddd9d2477bb5d5c3ac68d5cb20e1ad70f589c2cb120824148d4c06c040915

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
