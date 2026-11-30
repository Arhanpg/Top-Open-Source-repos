# FreeRTOS/iot-reference-nxp-rt1060

- Company: Amazon
- Account: freertos
- Repository: https://github.com/FreeRTOS/iot-reference-nxp-rt1060
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:07:15+00:00

## Project purpose

The project demonstrates how to integrate FreeRTOS modular software libraries with the hardware capabilities of the i.MX RT1060 Arm® Cortex®-M7 MCU and the enhanced security features of the Edgelock® SE050 secure element. The project contains reference implementations that show different IoT application tasks that run concurrently and securely communicate with AWS IoT. The implementation also shows how to perform over-the-air firmware updates that leverage the AWS IoT OTA service and secure bootloader capabilities from MCUBoot. The reference implementation runs on the i.MX RT1060-EVKB evaluation board and OM-SE050ARD secure element kit. For more details on the feature, see the NXP Featured IoT Reference Integration page on FreeRTOS.org.

## Why this project is used

Reference IoT project which integrates NXP IMXRT 1060 platform with FreeRTOS LTS libraries

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Python, CMake, C++, Batchfile, Shell, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: Middleware/FreeRTOS/lwip_osal/src/sys_arch.c, Middleware/NXP/hostLib/a71ch/app/configCli.c, Middleware/NXP/hostLib/a71ch/app/configCli.h, Middleware/NXP/hostLib/a71ch/app/configCliApdu.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/FreeRTOS/iot-reference-nxp-rt1060/blob/main/README.md
- README SHA: beeb98e0f3b1d2d8c4537bb7e755186e6d3f20ec
- Manifests: Middleware/NXP/hostLib/CMakeLists.txt, Middleware/NXP/sss/CMakeLists.txt, Middleware/NXP/hostLib/a71ch/CMakeLists.txt, Middleware/NXP/hostLib/accessManager/CMakeLists.txt, Middleware/NXP/hostLib/api/CMakeLists.txt, Middleware/NXP/hostLib/embSeEngine/CMakeLists.txt
- Sampled source files: Middleware/FreeRTOS/lwip_osal/src/sys_arch.c, Middleware/NXP/hostLib/a71ch/app/configCli.c, Middleware/NXP/hostLib/a71ch/app/configCli.h, Middleware/NXP/hostLib/a71ch/app/configCliApdu.c
- Git tree state: captured
- Evidence fingerprint: 882e2dd837f079217c84bea7bece27f81ab3eb143cf2a5b4f64ffa738e265d86

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
