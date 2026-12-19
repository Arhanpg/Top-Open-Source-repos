# Azure/Cerberus-Utility

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Cerberus-Utility
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:34:01+00:00

## Project purpose

The Cerberus utility is designed to support communication with PA-RoT and AC-RoT Cerberus devices. Cerberus utility CLI tools are supported on multiple platforms and an API is also available for tool development purposes.

## Why this project is used

The Cerberus Utility is an implementation of the Cerberus protocol to communicate with devices that implement it.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Makefile, Batchfile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aardvark_app/aardvark/aardvark.c, aardvark_app/aardvark/aardvark.h, aardvark_app/aardvark/aardvark_com.c, aardvark_app/aardvark/aardvark_com.h

## Setup and usage

- Note on API Usage: A call to **cerberus_remote_device_connect** is required before making any other API calls to send commands to the device.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/Cerberus-Utility/blob/main/README.md
- README SHA: 8896b6879b59c424f9ea38512aa91c86559f9b24
- Manifests: none
- Sampled source files: aardvark_app/aardvark/aardvark.c, aardvark_app/aardvark/aardvark.h, aardvark_app/aardvark/aardvark_com.c, aardvark_app/aardvark/aardvark_com.h
- Git tree state: captured
- Evidence fingerprint: e0ec4c47582f228f959e9ed22661992a5f7a578310ecb55f3c12995bde593411

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
