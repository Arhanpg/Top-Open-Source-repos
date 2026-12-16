# aws-samples/sample-openssl-kms-signer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-openssl-kms-signer](https://github.com/aws-samples/sample-openssl-kms-signer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-openssl-kms-signer/blob/main/README.md)
- README blob SHA: c12a05d9ff59822f3d9004b03e78c57b554a543d
- README bytes captured: 14861
- README truncated at capture limit: False
- Repository ID: 1490574883
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-16T05:44:02+00:00

### Short excerpt (up to 300 words)

> ./install.sh This copies the OpenSSL 3.5 to 4.0 **Protect KMS KEY PEM

### README headings

- OpenSSL Provider for CLI Signing with AWS KMS
- Scope of this sample
- Referencing a key: ARN or `KMS KEY` PEM
- Supported Key Types and Signing Algorithms
- Message size limits
- Supported signing parameters
- Tested platforms
- Requirements
- IAM permissions
- Build
- Install
- Usage Examples
- Check whether the provider is installed (loading the provider)
- Which providers to load
- Minting a `KMS KEY` PEM
- Extract public key from the KMS key PEM
- Generate a CSR
- Generate a self-signed certificate
- Generate a certificate from a CSR
- Signing
- RSA-PKCS and ECDSA with ECC_NIST_P521 (explicit digest with sha512)
- RSA-PSS
- ML-DSA/ED25519
- ML-DSA external-mu signing with user-supplied mu
- Environment Variable
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install

> ./install.sh This copies the

### Technology and requirements: Requirements

> OpenSSL 3.5 to 4.0

### Limitations and security: Security

> **Protect KMS KEY PEM

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 362,566 |
| Shell | 10,631 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Cargo.toml (capture: captured) — dependency clues: aws-config, aws-sdk-kms, tokio, tracing, tracing-subscriber

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-12-11T09:03:06Z
- Last pushed: 2026-12-11T08:02:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-openssl-kms-signer)
- [README](https://github.com/aws-samples/sample-openssl-kms-signer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-openssl-kms-signer/issues)
- [Releases](https://github.com/aws-samples/sample-openssl-kms-signer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
