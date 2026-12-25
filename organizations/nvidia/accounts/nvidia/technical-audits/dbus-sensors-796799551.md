# NVIDIA/dbus-sensors

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/dbus-sensors
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:28:49+00:00

## Project purpose

dbus-sensors is a collection of sensor applications that provide the xyz.openbmc_project.Sensor collection of interfaces. They read sensor values from hwmon, d-bus, or direct driver access to provide readings. Some advance non-sensor features such as fan presence, pwm control, and automatic cpu detection (x86) are also supported.

## Why this project is used

D-Bus configurable sensor scanning applications

## Core features

- runtime re-configurable from d-bus (entity-manager or the like): runtime re-configurable from d-bus (entity-manager or the like)
  - Evidence: README.md#key features
- isolated: each sensor type is isolated into its own daemon, so a bug in one: isolated: each sensor type is isolated into its own daemon, so a bug in one
  - Evidence: README.md#key features
- async single-threaded: uses sdbusplus/asio bindings: async single-threaded: uses sdbusplus/asio bindings
  - Evidence: README.md#key features
- multiple data inputs: hwmon, d-bus, direct driver access: multiple data inputs: hwmon, d-bus, direct driver access
  - Evidence: README.md#key features

## Technology stack

- Languages: C++, Meson, C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/nvidia-fw-write-protect/main.cpp, src/adc/ADCSensor.cpp, src/adc/ADCSensor.hpp, src/adc/ADCSensorMain.cpp

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/dbus-sensors/blob/develop/README.md
- README SHA: 5e37096fb351a610a946f2f7b4155ce61150853e
- Manifests: docs/mctp/Makefile
- Sampled source files: src/nvidia-fw-write-protect/main.cpp, src/adc/ADCSensor.cpp, src/adc/ADCSensor.hpp, src/adc/ADCSensorMain.cpp
- Git tree state: captured
- Evidence fingerprint: 84cd9da0936880723a3168fa15f0754cc49e7efc754947aa90f37d81788b8709

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
