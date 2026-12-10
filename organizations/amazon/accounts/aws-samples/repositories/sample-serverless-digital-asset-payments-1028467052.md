# aws-samples/sample-serverless-digital-asset-payments

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-serverless-digital-asset-payments](https://github.com/aws-samples/sample-serverless-digital-asset-payments)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-serverless-digital-asset-payments/blob/main/README.md)
- README blob SHA: 9804116d995600c7c97ef36a043ed2df819d564d
- README bytes captured: 14354
- README truncated at capture limit: False
- Repository ID: 1028467052
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

An open-source, serverless, EVM-compatible design for generating digital asset invoices, tracking payments, and sweeping funds into an offline treasury wallet. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:23:13+00:00

### Short excerpt (up to 300 words)

> The numbers of each 1. **npm run setup**: Run the following commands To deploy this solution, See CONTRIBUTING for more

### README headings

- Processing Digital Asset Payments on AWS
- Table of Contents
- Architecture
- Payment Flow Overview
- Technical Payment Flow
- Deployment
- Prerequisites
- Clone the Repository and Install Dependencies
- Configure Environment Variables
- Quick Start - Automated Installation
- 1. Make sure you have copied and configured your .env file
- 2. Run the complete setup
- Manual Installation
- Using the Payment System
- Create a Test Invoice and Send a Payment
- Send Testnet USDC
- Request a Specific Invoice
- API Reference
- Generate Invoice Endpoint
- Invoice Management API
- Get all pending invoices
- Cancel a pending invoice
- Delete a pending invoice
- Development and Testing
- Integration Test Features
- Clean Up Instructions
- Troubleshooting
- Common Issues
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Payment Flow Overview

> The numbers of each

### Features and capabilities: Integration Test Features

> 1. **npm run setup**:

### Getting started and usage: Clone the Repository and Install Dependencies

> Run the following commands

### Technology and requirements: Prerequisites

> To deploy this solution,

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 68,300 |
| JavaScript | 66,552 |
| Rust | 52,406 |
| TypeScript | 47,591 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-crypto/client-node, @aws-sdk/client-kms, @aws-sdk/client-secrets-manager, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, aws-sdk, bip39, cdk-nag, constructs, dotenv, esbuild, eslint, eslint-plugin-security, ethers, jest, prettier, qrcode
- lambda/invoice-management/package.json (capture: captured) — dependency clues: aws-sdk
- lambda/invoice/package.json (capture: captured) — dependency clues: @aws-crypto/client-node, aws-sdk, ethers, qrcode, uuid
- lambda/sweeper/package.json (capture: captured) — dependency clues: aws-sdk, ethers
- lambda/watcher/package.json (capture: captured) — dependency clues: aws-sdk, ethers
- non-evm-deployments/solana/package.json (capture: captured) — dependency clues: @aws-sdk/client-kms, @solana/spl-token, @solana/web3.js, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk-lib, aws-sdk, bip39, bs58, cdk-nag, constructs, dotenv, ed25519-hd-key, esbuild, eslint, eslint-plugin-security, jest, prettier

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 25
- Forks at capture: 11
- Last updated: 2026-10-27T19:46:53Z
- Last pushed: 2026-12-04T12:26:58Z
- Topics: aws, aws-cdk, aws-lambda, blockchain, crypto-payments, cryptocurrency, digital-assets, erc-20, ethereum, evm, evm-compatible, payment-gateway, payments, serverless, solana, stablecoin, sui, typescript, web3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-serverless-digital-asset-payments)
- [README](https://github.com/aws-samples/sample-serverless-digital-asset-payments/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-serverless-digital-asset-payments/issues)
- [Releases](https://github.com/aws-samples/sample-serverless-digital-asset-payments/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
