# aws-samples/sample-nitro-enclaves-wallet-signer-cpp

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nitro-enclaves-wallet-signer-cpp](https://github.com/aws-samples/sample-nitro-enclaves-wallet-signer-cpp)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nitro-enclaves-wallet-signer-cpp/blob/main/README.md)
- README blob SHA: ea0f2669c7e4dcbce557f316158739efc01e3683
- README bytes captured: 6794
- README truncated at capture limit: False
- Repository ID: 1288079422
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample multi-chain wallet signing service demonstrating AWS Nitro Enclaves + KMS attestation: private keys are decrypted only inside the enclave, gated by PCR0  attestation, and never leave enclave memory. Supports EVM (ECDSA), Bitcoin (Schnorr), Solana (Ed25519), and Ethereum Beacon (BLS).

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:22:37+00:00

### Short excerpt (up to 300 words)

> ┌─────────────────────────────────────────────────────────────────────┐ │ EC2 Instance AWS CLI with configured

### README headings

- Nitro Enclaves Wallet Signer C++
- Architecture
- Supported Chains
- Prerequisites
- Quick Start
- Provision AWS infra + store test keys + generate .env
- --profile defaults to "default", --region to ap-northeast-1
- Build kmstool (first time) + EIF + update KMS policy
- Start vsock-proxy + enclave
- KMS attestation decrypt → sign
- Benchmark (dev/debug, plaintext key)
- Project Structure
- Performance
- Cost: KMS Decrypt Strategy
- Teardown

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> ┌─────────────────────────────────────────────────────────────────────┐ │ EC2 Instance

### Technology and requirements: Prerequisites

> AWS CLI with configured

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C++ | 18,275 |
| Shell | 11,443 |
| HCL | 6,119 |
| CMake | 2,259 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- CMakeLists.txt (capture: captured)
- enclave/CMakeLists.txt (capture: captured)
- parent/CMakeLists.txt (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-07-03T09:32:49Z
- Last pushed: 2026-07-03T09:02:11Z
- Topics: attestation, aws-kms, aws-nitro-enclaves, confidential-computing, digital-signatures, key-management, wallet

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nitro-enclaves-wallet-signer-cpp)
- [README](https://github.com/aws-samples/sample-nitro-enclaves-wallet-signer-cpp/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nitro-enclaves-wallet-signer-cpp/issues)
- [Releases](https://github.com/aws-samples/sample-nitro-enclaves-wallet-signer-cpp/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
