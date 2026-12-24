# aws/aws-rndr-engine-for-openssl

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-rndr-engine-for-openssl
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:04:26+00:00

## Project purpose

A Random Number Generation Engine for OpenSSL making use of the Arm instruction RNDR.

## Why this project is used

A Random Number Generation Engine for OpenSSL making use of the Arm instruction RNDR.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Perl, CMake
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: arm_arch.h, armcap.c, eng_rndr.c, rndr_sanitytest.c

## Setup and usage

- Installation: Installation may require root privileges. To install, run:
- Installation: Set export OPENSSL_ENGINES=INSTALLATION_DIR environment variable in shell
- Installation: startup files. This will allow openssl to find the RNDR engine.
- Installation: If using OpenSSL 1.0.2, the engine will be called eng_rndr. If using OpenSSL
- Installation: 1.1.1 or above the engine will be called libeng_rndr.
- Installation: Verify installation works
- Installation: openssl engine -t -c libeng_rndr
- Installation: (rndr) Arm RNDR engine

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-rndr-engine-for-openssl/blob/main/README.md
- README SHA: bb5d450983224fa782a347e91a927ed720ed78c3
- Manifests: CMakeLists.txt
- Sampled source files: arm_arch.h, armcap.c, eng_rndr.c, rndr_sanitytest.c
- Git tree state: captured
- Evidence fingerprint: 0c14d7d51f4b45ef18dac662e984b8fa68d431c0eb77dbeaa2a40bd2882d37ca

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
