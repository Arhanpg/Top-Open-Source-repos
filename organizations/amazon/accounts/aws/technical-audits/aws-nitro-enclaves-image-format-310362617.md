# aws/aws-nitro-enclaves-image-format

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/aws-nitro-enclaves-image-format
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T23:35:25+00:00

## Project purpose

[status]: https://img.shields.io/github/actions/workflow/status/aws/aws-nitro-enclaves-image-format/ci.yml?branch=main [actions]: https://github.com/aws/aws-nitro-enclaves-image-format/actions?query=branch%3Amain [version]: https://img.shields.io/crates/v/aws-nitro-enclaves-image-format.svg [crates.io]: https://crates.io/crates/aws-nitro-enclaves-image-format [docs]: https://img.shields.io/docsrs/aws-nitro-enclaves-image-format [docs.rs]: https://docs.rs/aws-nitro-enclaves-image-format [msrv]: https://img.shields.io/badge/MSRV-1.94.1-blue

## Why this project is used

This library provides the definition of the enclave image format (EIF) file used in AWS Nitro Enclaves.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Rust
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-config, aws-nitro-enclaves-cose, aws-nitro-enclaves-image-format, aws-sdk-kms, aws-types, byteorder, chrono, ciborium, clap, crc, hex, num-derive, num-traits, openssl, regex, serde, serde_json, sha2, tempfile, tokio
- Build/package tools: Cargo manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: eif_build/src/main.rs, src/defs/mod.rs, src/lib.rs, src/utils/mod.rs

## Setup and usage

- Background on COSE Sign1 and usage in EIF: COSE Sign1 provides a signature structure to have a message signed by a single signer:
- Background on COSE Sign1 and usage in EIF: +-------------------------+-----------------+-------------------+
- Background on COSE Sign1 and usage in EIF: | COSE Headers | Payload | Signature |
- Background on COSE Sign1 and usage in EIF: +- - - - - - - - - - - - -+- - - - - - - - -+- - - - - - - - - -+
- Background on COSE Sign1 and usage in EIF: | protected | unprotected | plaintext | signature bytes |
- Background on COSE Sign1 and usage in EIF: +-------------------------+-----------------+-------------------+
- Background on COSE Sign1 and usage in EIF: The COSE Headers are divided into two buckets, the protected bucket contains metadata for the signature layer that is part of the data being signed (covered/protected by the signature),
- Background on COSE Sign1 and usage in EIF: while the unprotected bucket contains metadata that does not contribute towards the signature.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/aws-nitro-enclaves-image-format/blob/main/README.md
- README SHA: e5db2c45b7a50ea42835c7889843b61947c79ff4
- Manifests: Cargo.toml, eif_build/Cargo.toml
- Sampled source files: eif_build/src/main.rs, src/defs/mod.rs, src/lib.rs, src/utils/mod.rs
- Git tree state: captured
- Evidence fingerprint: 1b055b8337fa77fbaa8b4541b61980398461039994fffc74b5660935074dcc8f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
