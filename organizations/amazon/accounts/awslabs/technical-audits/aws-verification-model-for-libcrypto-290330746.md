# awslabs/aws-verification-model-for-libcrypto

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-verification-model-for-libcrypto
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:15:32+00:00

## Project purpose

Formal verification tools, such as CBMC, often require "verification models" of libraries in order to verify code that uses these libraries. These models provide an abstract implementation of the library API, as opposed to the concrete implementation the library itself provides. For example, the concrete implementation of a hash-function might invoke a complicated cryptographic routine. The abstract implementation, on the other hand, might simply assert that the pointers given are valid, and then return an "unconstrained" (AKA "non-deterministic") value. This allows verification tools to focus on the contracts guaranteed by the API, without having to spend time and memory analyzing the detailed implementation. It also helps make proofs robust against changes to the library implementation: as long as the library continues to implement the API described in the model, the proof will hold, e

## Why this project is used

Partial verification model for openssl.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: include/bn_utils.h, include/ec_utils.h, include/evp_utils.h, include/openssl/aes.h

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-verification-model-for-libcrypto/blob/main/README.md
- README SHA: 7586fa11a3701f6acd91c4bddbee0819d5ea7987
- Manifests: none
- Sampled source files: include/bn_utils.h, include/ec_utils.h, include/evp_utils.h, include/openssl/aes.h
- Git tree state: captured
- Evidence fingerprint: b34aa332dfc866718b3546bca9e98952ad920eb42cb9e2e52b562774e4e92466

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
