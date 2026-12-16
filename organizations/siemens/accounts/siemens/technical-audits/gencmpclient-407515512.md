# siemens/gencmpclient

- Company: Siemens
- Account: Siemens
- Repository: https://github.com/siemens/gencmpclient
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T07:56:51+00:00

## Project purpose

This is a generic [Certificate Management Protocol (CMP)](https://www.rfc-editor.org/rfc/rfc9810.html) client library with

## Why this project is used

generic CMP [RFC 9810, RFC 9483] client library and CLI, based on OpenSSL

## Core features

- OpenSSL 3.0 sufficiently covered the CMPv2 features defined in: OpenSSL 3.0 sufficiently covered the CMPv2 features defined in
  - Evidence: README.md#CMP features and OpenSSL versions
- In OpenSSL 3.2, "Get CA Certificates" and "Get Root CA Certificate Update": In OpenSSL 3.2, "Get CA Certificates" and "Get Root CA Certificate Update"
  - Evidence: README.md#CMP features and OpenSSL versions
- In OpenSSL 3.3, support for certificate profiles and: In OpenSSL 3.3, support for certificate profiles and
  - Evidence: README.md#CMP features and OpenSSL versions
- In OpenSSL 3.4, "Get Certificate Request Template" and "CRL Update Retrieval" were added.: In OpenSSL 3.4, "Get Certificate Request Template" and "CRL Update Retrieval" were added.
  - Evidence: README.md#CMP features and OpenSSL versions
- In OpenSSL 3.5, support for central key generation was added.: In OpenSSL 3.5, support for central key generation was added.
  - Evidence: README.md#CMP features and OpenSSL versions

## Technology stack

- Languages: C, Makefile, Perl, CMake, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/credential_loading.c, src/genericCMPClient.c, src/genericCMPClient_util.c, include/credential_loading.h

## Setup and usage

- Linux installation: On a Debian or Ubuntu system the prerequisites may be installed simply as follows:
- Linux installation: sudo apt install cmake libssl-dev libc-dev linux-libc-dev
- Linux installation: while sudo apt install git make gcc wget
- Linux installation: usually is not needed as far as these tools are pre-installed.
- macOS installation: On macOS the prerequisites may be installed
- macOS installation: by executing the following in a terminal:
- macOS installation: brew install git make openssl cmake wget perl
- macOS installation: For making sure that OpenSSL version 3 is installed:

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/siemens/gencmpclient/blob/master/README.md
- README SHA: e1768685defca308d0170f48b6ae8c85f7eac3c0
- Manifests: CMakeLists.txt
- Sampled source files: src/credential_loading.c, src/genericCMPClient.c, src/genericCMPClient_util.c, include/credential_loading.h
- Git tree state: captured
- Evidence fingerprint: f5a4c58e108830e331f950dfa4c2ceb59640070fb2b8715e414ad62da7e5a6cd

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
