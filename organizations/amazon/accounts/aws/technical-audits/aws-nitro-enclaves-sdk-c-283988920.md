# aws/aws-nitro-enclaves-sdk-c

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-nitro-enclaves-sdk-c
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:24:37+00:00

## Project purpose

This project is licensed under the Apache-2.0 License.

## Why this project is used

This repo provides a C API for AWS Nitro Enclaves, including a KMS SDK that integrates it with attestation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, CMake, Shell, PowerShell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: CMake configuration, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bin/kmstool-enclave-cli/main.c, bin/kmstool-enclave/main.c, bin/kmstool-instance/main.c, bin/kmstool-enclave-cli/build.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Security issue notifications: If you discover a potential security issue in the Nitro Enclaves SDK for C, we ask that you notify AWS
- Security issue notifications: vulnerability reporting page.
- Security issue notifications: Please do **not** create a public GitHub issue.

## Evidence and provenance

- README: https://github.com/aws/aws-nitro-enclaves-sdk-c/blob/main/README.md
- README SHA: ecae9a81602ac120908d9accd57060569225f4da
- Manifests: CMakeLists.txt, bin/kmstool-enclave-cli/CMakeLists.txt, bin/kmstool-enclave/CMakeLists.txt, bin/kmstool-instance/CMakeLists.txt, tests/kmstool-enclaves/CMakeLists.txt, tests/kmstool-enclaves-cli/test-enclave/Dockerfile
- Sampled source files: bin/kmstool-enclave-cli/main.c, bin/kmstool-enclave/main.c, bin/kmstool-instance/main.c, bin/kmstool-enclave-cli/build.sh
- Git tree state: captured
- Evidence fingerprint: f92d3bce169d1fd7530288530f13fb2ca8402e9039985f3160d876f4dd30b44c

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
