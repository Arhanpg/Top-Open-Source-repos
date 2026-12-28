# aws-samples/sample-offchain-to-onchain-settlement

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-offchain-to-onchain-settlement](https://github.com/aws-samples/sample-offchain-to-onchain-settlement)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-offchain-to-onchain-settlement/blob/main/README.md)
- README blob SHA: a1c194455252f357d2141833710f1c7393cd1716
- README bytes captured: 14184
- README truncated at capture limit: False
- Repository ID: 1197541725
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Open-source, serverless reference architecture for bridging traditional financial messaging (SWIFT/ISO 20022) to digital asset settlement.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-28T00:04:37+00:00

### Short excerpt (up to 300 words)

> cd cre && go See also: AWS CLI configured with **Separation of duties**: CRE

### README headings

- Bridging financial messaging systems to digital asset settlement
- Table of Contents
- Architecture
- Key Security Properties
- Idempotency
- Settlement Intents
- Repository Structure
- Prerequisites
- Deployment
- Quick Start (Recommended)
- 1. Configure your private key
- Edit .env and set PRIVATE_KEY (funded Sepolia account, with 0x prefix)
- 2. Deploy everything
- Manual Deployment
- Step 1: Deploy AWS Infrastructure
- Deploy
- Step 2: Configure Environment Variables
- Copy sample environment file
- Edit .env and set your PRIVATE_KEY (funded Sepolia account, with 0x prefix)
- All other variables (KMS_SIGNER, YOUR_ADDRESS, contract addresses) will be auto-populated by the deployment script
- Step 3: Get KMS Signer Address
- Step 4: Deploy Smart Contracts (Sepolia)
- Step 5: Update AWS with Contract Address
- Step 6: Configure CRE Workflow
- Install CRE workflow dependencies
- Get API key from CloudFormation
- Get API base URL
- Add API key and private key to CRE .env
- Update CRE config with deployed contract address
- Verify CRE config

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install CRE workflow dependencies

> cd cre && go

### Architecture and design: Architecture

> See also:

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Key Security Properties

> **Separation of duties**: CRE

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 92,885 |
| TypeScript | 61,380 |
| Go | 58,705 |
| Rust | 24,770 |
| Solidity | 20,687 |
| Shell | 12,127 |
| JavaScript | 616 |
| HTML | 372 |
| CSS | 23 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- aws/requirements.txt (capture: captured) — dependency clues: boto3
- cre/go.mod (capture: captured) — dependency clues: github.com/davecgh/go-spew, github.com/decred/dcrd/dcrec/secp256k1/v4, github.com/ethereum/go-ethereum, github.com/go-viper/mapstructure/v2, github.com/holiman/uint256, github.com/pmezard/go-difflib, github.com/shopspring/decimal, github.com/smartcontractkit/chainlink-protos/cre/go, github.com/smartcontractkit/cre-sdk-go, github.com/smartcontractkit/cre-sdk-go/capabilities/blockchain/evm, github.com/smartcontractkit/cre-sdk-go/capabilities/networking/http, github.com/smartcontractkit/cre-sdk-go/capabilities/scheduler/cron, github.com/stretchr/testify, golang.org/x/crypto, golang.org/x/sys, google.golang.org/protobuf, gopkg.in/yaml.v3
- infra/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs
- web-ui/package.json (capture: captured) — dependency clues: @eslint/js, @tailwindcss/vite, @tanstack/react-query, @types/node, @types/react, @types/react-dom, @vitejs/plugin-react, eslint, eslint-plugin-react-hooks, eslint-plugin-react-refresh, globals, react, react-dom, react-router-dom, tailwindcss, typescript, typescript-eslint, viem, vite
- non-evm-deployments/solana/Cargo.toml (capture: captured)
- non-evm-deployments/solana/package.json (capture: captured) — dependency clues: @coral-xyz/anchor, @noble/curves, @noble/hashes, @solana/spl-token, @solana/web3.js, @types/chai, @types/mocha, @types/node, chai, mocha, ts-mocha, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 10
- Forks at capture: 1
- Last updated: 2026-11-06T04:39:29Z
- Last pushed: 2026-12-24T17:30:48Z
- Topics: amazon-web-services, aws, blockchain, chainlink, cre, digital-asset-settlement, digital-assets, evm, financial-messaging, iso20022, orchestration, serverless, smart-contracts, solidity, stablecoin, swift, tokenization, tokenized-deposit, web3

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-offchain-to-onchain-settlement)
- [README](https://github.com/aws-samples/sample-offchain-to-onchain-settlement/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-offchain-to-onchain-settlement/issues)
- [Releases](https://github.com/aws-samples/sample-offchain-to-onchain-settlement/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
