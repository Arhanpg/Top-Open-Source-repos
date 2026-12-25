# NVIDIA/edk2-redfish-client

- Company: NVIDIA
- Account: NVIDIA
- Repository: https://github.com/NVIDIA/edk2-redfish-client
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T20:07:57+00:00

## Project purpose

This repository holds EDKII Redfish client libraries, drivers and applications. EDKII Redfish client work with EDKII RedfishPkg, and provides the functionality to support Redfish service hosted by Board Management Controller (BMC) in server. Please check Readme.md for the design of UEFI Redfish EDK2 implementation.

## Why this project is used

NVIDIA fork of tianocore/edk2-redfish-client

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, NASL, CMake, Python, BitBake
- Frameworks/libraries: Unknown / not established
- Dependency names: Werkzeug, flask, pyOpenSSL
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_0/AccelerationFunction.V1_0_0.c, RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_1/AccelerationFunction.V1_0_1.c, RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_2/AccelerationFunction.V1_0_2.c, RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_3/AccelerationFunction.V1_0_3.c

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/NVIDIA/edk2-redfish-client/blob/main/README.md
- README SHA: 545b6b4274704872b5bee83954bc58bd9f908545
- Manifests: Tools/Redfish-Profile-Simulator/requirements.txt, RedfishClientPkg/ConverterLib/src/_build/CMakeLists.txt
- Sampled source files: RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_0/AccelerationFunction.V1_0_0.c, RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_1/AccelerationFunction.V1_0_1.c, RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_2/AccelerationFunction.V1_0_2.c, RedfishClientPkg/ConverterLib/src/AccelerationFunction/AccelerationFunction.V1_0_3/AccelerationFunction.V1_0_3.c
- Git tree state: captured
- Evidence fingerprint: c7cd8d1d6883d0c04ffafa01326b06b28e8773d6fddfa2732b101f8eb0ea93cc

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
