# Azure/Project-Cerberus

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Project-Cerberus
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T09:14:37+00:00

## Project purpose

Project Cerberus is designed to be a hardware root of trust (RoT) for server platforms. It provides functionality to enforce secure boot for firmware on devices with or without intrinsic secure boot capabilities. It also provides a mechanism to securely attest to the state of the device firmware.

## Why this project is used

Project Cerberus is designed to be a hardware root of trust (RoT) for server platforms. It provides functionality to enforce secure boot for firmware on devices with or without intrinsic secure boot capabilities. It also provides a mechanism to securely attest to the state of the device firmware.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Python, Shell, CMake, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: pycryptodome, pytest, xmlschema
- Build/package tools: CMake configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: core/acvp/acvp_logging.h, core/acvp/acvp_override.h, core/acvp/acvp_proto.c, core/acvp/acvp_proto.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Project-Cerberus/blob/master/README.md
- README SHA: 483111fb7de0203ea10fa88d57556332a2236bce
- Manifests: tools/manifest_tools/requirements.txt, tools/manifest_visualizer/Makefile, tools/ocp_recovery/Makefile, projects/linux/testing/CMakeLists.txt, tools/testing/unseal/CMakeLists.txt
- Sampled source files: core/acvp/acvp_logging.h, core/acvp/acvp_override.h, core/acvp/acvp_proto.c, core/acvp/acvp_proto.h
- Git tree state: captured
- Evidence fingerprint: 28398b9411c7b6e0804b5b848a1121ebb7ce39c65a85ef01135edc911bf32c51

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
