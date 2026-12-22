# microsoft/AziHSM-Guest

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AziHSM-Guest
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-22T20:45:28+00:00

## Project purpose

Welcome to the repository for the **Azure Integrated HSM** (**AziHSM**) guest stack. Here, you'll find:

## Why this project is used

Samples and documentation for using AziHSM and binaries to interface with it.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, PowerShell, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: azure-identity, azure-mgmt-compute, azure-mgmt-network, azure-mgmt-resource
- Build/package tools: Cargo manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: samples/rust/kmpp/common/src/lib.rs, samples/rust/kmpp/ecdsa-sign-verify/src/main.rs, samples/rust/kmpp/rsa-encrypt-decrypt/src/main.rs, samples/rust/kmpp/rsa-sign-verify/src/main.rs

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AziHSM-Guest/blob/main/README.md
- README SHA: 9bd5bef0257bd366a25693df21fb9db26d5200b5
- Manifests: azure_sdk/python/requirements.txt, samples/cpp/kmpp/Makefile, samples/rust/kmpp/Cargo.toml, samples/cpp/kmpp/RSA-ENCRYPT-DECRYPT/Makefile, samples/cpp/kmpp/RSA-SIGN-VERIFY/Makefile, samples/cpp/kmpp/tests/Makefile
- Sampled source files: samples/rust/kmpp/common/src/lib.rs, samples/rust/kmpp/ecdsa-sign-verify/src/main.rs, samples/rust/kmpp/rsa-encrypt-decrypt/src/main.rs, samples/rust/kmpp/rsa-sign-verify/src/main.rs
- Git tree state: captured
- Evidence fingerprint: 0678e879d89cd65b56453f15a364c62ac9c6af97b8a3f362445303f124f8da90

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
