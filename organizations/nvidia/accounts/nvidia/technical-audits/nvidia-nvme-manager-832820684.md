# NVIDIA/nvidia-nvme-manager

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/nvidia-nvme-manager
- Default branch: develop
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:30:48+00:00

## Project purpose

A D-Bus based NVMe device management daemon for OpenBMC systems. This service discovers, monitors, and manages NVMe drives through the NVMe Management Interface (NVMe-MI) over MCTP (Management Component Transport Protocol).

## Why this project is used

Manage NVME drives via MCTP

## Core features

- **Parallel Updates**: Update multiple NVMe drives simultaneously: **Parallel Updates**: Update multiple NVMe drives simultaneously
  - Evidence: README.md#Tool Features
- **Chunked Transfer**: Downloads firmware in 4KB chunks for reliability: **Chunked Transfer**: Downloads firmware in 4KB chunks for reliability
  - Evidence: README.md#Tool Features
- **Retry Logic**: Automatic retry for transient failures: **Retry Logic**: Automatic retry for transient failures
  - Evidence: README.md#Tool Features
- **Event Logging**: Generates Redfish-style events for update progress: **Event Logging**: Generates Redfish-style events for update progress
  - Evidence: README.md#Tool Features
- **D-Bus Integration**: Logs update events to OpenBMC logging infrastructure: **D-Bus Integration**: Logs update events to OpenBMC logging infrastructure
  - Evidence: README.md#Tool Features

## Technology stack

- Languages: C++, Meson, C
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/NVMeDevice.cpp, src/NVMeDeviceMain.cpp, src/NVMeFwUpdateHandler.cpp, src/NVMeMi.cpp

## Setup and usage

- Tool Usage: NVMeFwUpdate /path/to/firmware.bin GB232 \
- Tool Usage: /xyz/openbmc_project/inventory/system/chassis/motherboard/drive 200
- Tool Usage: #Update multiple drives in parallel
- Tool Usage: NVMeFwUpdate /path/to/firmware.bin GB232 \
- Tool Usage: /xyz/openbmc_project/inventory/system/chassis/motherboard/drive 200 201 202
- Tool Usage: #Enable verbose logging
- Tool Usage: NVMeFwUpdate /path/to/firmware.bin GB232 \
- Tool Usage: /xyz/openbmc_project/inventory/system/chassis/motherboard/drive 200 201 -v

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/nvidia-nvme-manager/blob/develop/README.md
- README SHA: 3fb30e8803230b48e9b1d4050f14c25269013a60
- Manifests: none
- Sampled source files: src/NVMeDevice.cpp, src/NVMeDeviceMain.cpp, src/NVMeFwUpdateHandler.cpp, src/NVMeMi.cpp
- Git tree state: captured
- Evidence fingerprint: 6da5f159f9a071f97b02e2664e659c54f0af8c62e99efac62627bbe5fe7e3e30

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
