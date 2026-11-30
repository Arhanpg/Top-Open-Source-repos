# FreeRTOS/coreMQTT-Agent

- Company: Amazon
- Account: freertos
- Repository: https://github.com/FreeRTOS/coreMQTT-Agent
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T01:54:48+00:00

## Project purpose

The coreMQTT Agent library is a high level API that adds thread safety to the coreMQTT library. The library provides thread safe equivalents to the coreMQTT's APIs, greatly simplifying its use in multi-threaded environments. The coreMQTT Agent library manages the MQTT connection by serializing the access to the coreMQTT library and reducing implementation overhead (e.g., removing the need for the application to repeatedly call to MQTT_ProcessLoop). This allows your multi-threaded applications to share the same MQTT connection, and enables you to design an embedded application without having to worry about coreMQTT thread safety.

## Why this project is used

Implements an MQTT agent (or daemon) task for simple MQTT connection sharing among different threads of execution.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: source/core_mqtt_agent.c, source/core_mqtt_agent_command_functions.c, source/include/core_mqtt_agent.h, source/include/core_mqtt_agent_command_functions.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Unit Test Platform Prerequisites: - For running unit tests
- Unit Test Platform Prerequisites: - **C90 compiler** like gcc
- Unit Test Platform Prerequisites: - **CMake 3.13.0 or later**
- Unit Test Platform Prerequisites: - **Ruby 2.0.0 or later** is additionally required for the CMock test framework (that we use).
- Unit Test Platform Prerequisites: - For running the coverage target, **gcov** and **lcov** are additionally required.

## Evidence and provenance

- README: https://github.com/FreeRTOS/coreMQTT-Agent/blob/main/README.md
- README SHA: 4701ae463e96de55ab9ead28d57da1ba99784907
- Manifests: test/CMakeLists.txt, test/unit-test/CMakeLists.txt, test/cbmc/proofs/MQTTAgent_CancelAll/Makefile, test/cbmc/proofs/MQTTAgent_CommandLoop/Makefile, test/cbmc/proofs/MQTTAgent_Connect/Makefile, test/cbmc/proofs/MQTTAgent_Disconnect/Makefile
- Sampled source files: source/core_mqtt_agent.c, source/core_mqtt_agent_command_functions.c, source/include/core_mqtt_agent.h, source/include/core_mqtt_agent_command_functions.h
- Git tree state: captured
- Evidence fingerprint: 222bfbd7751f06324fc9e70203f05786310a07c18676685343e299951ee08fc3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
