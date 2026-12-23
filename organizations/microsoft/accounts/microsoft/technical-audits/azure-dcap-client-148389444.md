# microsoft/Azure-DCAP-Client

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Azure-DCAP-Client
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T08:58:19+00:00

## Project purpose

This library serves as a quoting data provider plugin for the Intel SGX Data Center Attestation Primitives (DCAP). Specifically, the Intel DCAP library will search out and load provider plugins, such as the Azure DCAP Client. This provider plugin is then used to fetch certain data files, such as platform certificates, TCB structures, and revocation lists.

## Why this project is used

Interfaces between SGX SDKs and the Azure Attestation SGX Certification Cache.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C++, C, Groovy, PowerShell, Makefile, Batchfile, Shell, CMake, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/UnitTest/main.cpp, src/dcap_provider.cpp, src/dcap_provider.h, src/environment.h

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Azure-DCAP-Client/blob/master/README.md
- README SHA: 40883e19ffa8f3b6f45067d13e6b72d9be1b681c
- Manifests: .jenkins/Dockerfile, src/Linux/CMakeLists.txt
- Sampled source files: src/UnitTest/main.cpp, src/dcap_provider.cpp, src/dcap_provider.h, src/environment.h
- Git tree state: captured
- Evidence fingerprint: 076e90a72c8d7947ceac8c77f516eb2c47bee6318dfef4e4f81911d4a469855b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
