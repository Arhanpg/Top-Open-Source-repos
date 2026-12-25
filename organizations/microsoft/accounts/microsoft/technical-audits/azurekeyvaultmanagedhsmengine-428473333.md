# microsoft/AzureKeyVaultManagedHSMEngine

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureKeyVaultManagedHSMEngine
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:28:33+00:00

## Project purpose

An Azure Managed HSM Provider compatible with OpenSSL 3.x that enables applications to use private keys stored in Azure Managed HSM without exposing the keys. **Private keys never leave the HSM** - all cryptographic operations are performed remotely via the Azure REST API.

## Why this project is used

Azure Key Vault and Managed HSM Engine, compatible with OpenSSL

## Core features

- **Support OpenSSL 3.0x Provider** In OpenSSL 3.0 and later, Providers are the new way the library handles cryptographic algorithms. Supports include the self-si: **Support OpenSSL 3.0x Provider** In OpenSSL 3.0 and later, Providers are the new way the library handles cryptographic algorithms. Supports include the self-signed x509 certificate with private keys in Azure Managed HSM. Details see src_provider_rust/runtest.sh and src_provider_rust/runtest.bat.
  - Evidence: README.md#Key Features
- **NGINX/gRPC Keyless TLS (Transport Layer Security) Support (Linux only)**: During TLS handshake, private keys never leave the Azure Managed HSM. The private ke: **NGINX/gRPC Keyless TLS (Transport Layer Security) Support (Linux only)**: During TLS handshake, private keys never leave the Azure Managed HSM. The private key is loaded via OSSL_STORE integration. Details see nginx-example and grpc-example
  - Evidence: README.md#Key Features
- **RSA Support**: RSA-PSS and PKCS#1 v1.5 signing (2048, 3072, 4096 bit keys): **RSA Support**: RSA-PSS and PKCS#1 v1.5 signing (2048, 3072, 4096 bit keys)
  - Evidence: README.md#Key Features
- **EC Support**: ECDSA signing with P-256, P-384, P-521 curves: **EC Support**: ECDSA signing with P-256, P-384, P-521 curves
  - Evidence: README.md#Key Features
- **RUST Cross-Platform support**: Works on Linux and Windows: **RUST Cross-Platform support**: Works on Linux and Windows
  - Evidence: README.md#Key Features
- **AI enlightened** The Rust version provider is 100% built by Github Copilot (See the commits history, NO HUMAN DEVELOPER can ever develop in such a intensive w: **AI enlightened** The Rust version provider is 100% built by Github Copilot (See the commits history, NO HUMAN DEVELOPER can ever develop in such a intensive way). See also .github/copilot-instructions.md
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Rust, Shell, Batchfile, PowerShell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: anyhow, azure_core, azure_identity, base64, env_logger, foreign-types, http, hyper-util, libc, log, once_cell, openssl, openssl-sys, prost, reqwest, serde, serde_json, tempfile, thiserror, tokio, tokio-openssl, tokio-stream, tonic, tonic-build, tower
- Build/package tools: Cargo manifest, Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src_provider_rust/src/lib.rs, src_provider_rust/grpc-example-tonic-mtls/src/client.rs, src_provider_rust/grpc-example-tonic-mtls/src/hsm_key.rs, src_provider_rust/grpc-example-tonic-mtls/src/server.rs

## Setup and usage

No setup information established.

## Limitations and caveats

- Security: See SECURITY.md for reporting vulnerabilities.

## Evidence and provenance

- README: https://github.com/microsoft/AzureKeyVaultManagedHSMEngine/blob/main/README.md
- README SHA: 593f9a990b933d5fc72589f2c1b291efc0d2b633
- Manifests: src_provider_rust/Cargo.toml, src_provider_rust/Dockerfile, src_provider_rust/grpc-example-tonic-mtls/Cargo.toml, src_provider_rust/grpc-example/Cargo.toml
- Sampled source files: src_provider_rust/src/lib.rs, src_provider_rust/grpc-example-tonic-mtls/src/client.rs, src_provider_rust/grpc-example-tonic-mtls/src/hsm_key.rs, src_provider_rust/grpc-example-tonic-mtls/src/server.rs
- Git tree state: captured
- Evidence fingerprint: c148974acbd357b148d1b0fa48e35a15351b5918bfe05e1e3b5d8435191d478a

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
