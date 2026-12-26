# google/channel-id-enclave

- Company: Alphabet (Google)
- Account: google
- Repository: https://github.com/google/channel-id-enclave
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T08:54:42+00:00

## Project purpose

There are two related patches in this project: The BoringSSL patch enables an opaque key for Channel ID, and the Chromium patch enables an opaque key along with providing an implementation of hardware-backed keys using the Intel SGX SDK. Together, these patches demonstrate how Chromium could store its Channel ID private keys in an Intel SGX enclave.

## Why this project is used

Stores Chromium Channel ID private keys in an Intel SGX enclave.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/google/channel-id-enclave/blob/master/README.md
- README SHA: a3455a2f2cebc7b5f54e9e55e294f74e713c3f47
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: aa8512799332e8e115ac240d4e8fed1e3d4b378ae883739bbc1878885470a6c3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
