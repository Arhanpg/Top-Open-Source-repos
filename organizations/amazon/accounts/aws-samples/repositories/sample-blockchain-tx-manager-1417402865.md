# aws-samples/sample-blockchain-tx-manager

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-blockchain-tx-manager](https://github.com/aws-samples/sample-blockchain-tx-manager)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-blockchain-tx-manager/blob/main/README.md)
- README blob SHA: 781655ba8b030801fa508113d064f56b770d2507
- README bytes captured: 68407
- README truncated at capture limit: False
- Repository ID: 1417402865
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample reference implementation for EVM transaction management on AWS: DynamoDB nonce management, AWS Nitro Enclaves signing, and transaction lifecycle tracking. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T21:01:37+00:00

### Short excerpt (up to 300 words)

> A multi-EVM-chain deployment has NITRO_SECRET_ID=nitro-wallet/treasury-key ./scripts/deploy-nitro-stack.sh dev us-east-1 ┌──────────────────────────────────────────────────────────────────────────┐ │ Transaction Flow AWS account with appropriate Private keys are generated

### README headings

- Ethereum Transaction Manager
- Documentation
- Architecture
- Components
- nonce_manager
- tx_broadcast_lambda
- tx_watcher
- DynamoDB Schema
- Signing Backends
- Nitro Enclave (Sample Default)
- Alternative Backends
- Design Decisions
- Why DynamoDB as the Sole Nonce Authority?
- Why DynamoDB for Transaction State?
- Why Separate Lambda and Watcher?
- Why WebSocket Block Subscriptions?
- Nonce Management Strategy
- Deployment
- Security Model
- Multi-EVM-Chain Architecture
- Step 1: Deploy Nitro Enclave Stack
- Quick start (NITRO_SECRET_ID = the one wallet the signer uses; default nitro-wallet/<env>)
- Or manually:
- Step 2: Deploy TX Manager Stack(s)
- Deploy for Sepolia testnet (dev)
- Strict configuration profile (environment=prod), shown here on a testnet. It refuses
- plaintext RPC URLs (the endpoints, which embed the provider API key, must come from
- Secrets Manager), requires an alarm subscriber, and rejects TLS verification bypass.
- It is the strictest profile the sample offers, not an endorsement for mainnet use as-is.
- Other chains: one RPC secret per chain, same Nitro endpoint

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> A multi-EVM-chain deployment has

### Getting started and usage: Quick start (NITRO_SECRET_ID = the one wallet the signer uses; default nitro-wallet/<env>)

> NITRO_SECRET_ID=nitro-wallet/treasury-key ./scripts/deploy-nitro-stack.sh dev us-east-1

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────────────────────┐ │ Transaction Flow

### Technology and requirements: Prerequisites

> AWS account with appropriate

### Limitations and security: Security Model

> Private keys are generated

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Rust | 682,506 |
| Python | 210,208 |
| TypeScript | 85,163 |
| Shell | 71,713 |
| Dockerfile | 9,424 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, source-map-support, ts-node, typescript
- nitro_enclave_signer/pyproject.toml (capture: captured)
- nitro_enclave_signer/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- nonce_manager/Cargo.toml (capture: captured) — dependency clues: alloy, anyhow, async-trait, aws-config, aws-sdk-dynamodb, aws-sdk-secretsmanager, chrono, serde, serde_json, thiserror, tokio, tokio-test, tracing, tracing-subscriber
- tx_broadcast_lambda/Cargo.toml (capture: captured) — dependency clues: alloy, anyhow, async-trait, aws-config, aws-credential-types, aws-sdk-dynamodb, aws-sdk-secretsmanager, aws-sigv4, chrono, hex, jsonwebtoken, lambda_http, lambda_runtime, nonce_manager, once_cell, rand, reqwest, rustls, serde, serde_json
- tx_broadcast_lambda/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-10T22:10:50Z
- Last pushed: 2026-11-10T21:35:19Z
- Topics: amazon-dynamodb, aws-cdk, aws-lambda, aws-nitro-enclaves, aws-samples, blockchain, ethereum, evm, nonce-management, rust

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-blockchain-tx-manager)
- [README](https://github.com/aws-samples/sample-blockchain-tx-manager/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-blockchain-tx-manager/issues)
- [Releases](https://github.com/aws-samples/sample-blockchain-tx-manager/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
