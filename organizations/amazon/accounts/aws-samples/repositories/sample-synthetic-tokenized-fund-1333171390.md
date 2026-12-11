# aws-samples/sample-synthetic-tokenized-fund

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-synthetic-tokenized-fund](https://github.com/aws-samples/sample-synthetic-tokenized-fund)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-synthetic-tokenized-fund/blob/main/README.md)
- README blob SHA: 228c3bbc536f942f426e7bf60ed56669bd68cd20
- README bytes captured: 9481
- README truncated at capture limit: False
- Repository ID: 1333171390
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS sample for synthetic tokenized funds using Chainlink CRE, Solidity, USDC collateral, and real-time market data to create synthetic on-chain S&P 500 exposure.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:44:11+00:00

### Short excerpt (up to 300 words)

> cp .env.example .env **AWS backend** — Lambda **Also needed:** AWS credentials **Reentrancy Protection**: OpenZeppelin ReentrancyGuard

### README headings

- Tokenized Funds on AWS with Chainlink CRE
- Contents
- Architecture
- How It Works
- Smart Contracts
- Protocol Economics
- Project Structure
- Prerequisites
- Quick Start (One Command)
- Edit .env with your PRIVATE_KEY (with 0x prefix) and FINNHUB_API_KEY
- 1. Deploy AWS Lambda (API Gateway + DynamoDB)
- 2. Deploy CRE oracle contracts (PriceFeed + CollateralizationMonitor)
- 3. Deploy minter contracts (SyntheticToken + SyntheticMinter)
- 4. Wire CRE feeds into minter
- 5. Configure and run CRE workflow
- Edit .env: CRE_ETH_PRIVATE_KEY=<64-hex-chars-NO-0x-prefix>
- Using the Protocol
- Testing
- Foundry unit tests
- Lambda tests
- Web UI
- Running
- Open http://localhost:3000
- Features
- Requirements
- Component Documentation
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick Start (One Command)

> cp .env.example .env

### Architecture and design: How It Works

> **AWS backend** — Lambda

### Technology and requirements: Prerequisites

> **Also needed:** AWS credentials

### Limitations and security: Security

> **Reentrancy Protection**: OpenZeppelin ReentrancyGuard

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Solidity | 4,780,564 |
| JavaScript | 1,618,254 |
| Shell | 109,130 |
| Python | 64,009 |
| HTML | 61,617 |
| TypeScript | 39,409 |
| Go | 23,875 |
| JSON5 | 4,119 |
| Makefile | 1,714 |
| Ruby | 103 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- sample-cre-pricefeeds-por/aws-oracle-cre/go.mod (capture: captured) — dependency clues: github.com/Microsoft/go-winio, github.com/ProjectZKM/Ziren/crates/go-runtime/zkvm_runtime, github.com/StackExchange/wmi, github.com/bits-and-blooms/bitset, github.com/cespare/xxhash/v2, github.com/consensys/gnark-crypto, github.com/crate-crypto/go-eth-kzg, github.com/davecgh/go-spew, github.com/deckarep/golang-set/v2, github.com/decred/dcrd/dcrec/secp256k1/v4, github.com/ethereum/c-kzg-4844/v2, github.com/ethereum/go-ethereum, github.com/fsnotify/fsnotify, github.com/go-logr/logr, github.com/go-logr/stdr, github.com/go-ole/go-ole, github.com/go-viper/mapstructure/v2, github.com/google/uuid, github.com/gorilla/websocket, github.com/holiman/uint256
- sample-cre-pricefeeds-por/price-feed-por-dynamodb-crud/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/jest, @types/node, esbuild, jest, ts-jest, typescript
- sample-cre-pricefeeds-por/price-feed-por-dynamodb-crud/src/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/lib-dynamodb, @types/aws-lambda, @types/node, esbuild, typescript
- synthetic-asset-minter/lib/forge-std/package.json (capture: captured)
- synthetic-asset-minter/lib/openzeppelin-contracts/package.json (capture: captured) — dependency clues: @changesets/changelog-github, @changesets/cli, @changesets/pre, @changesets/read, @eslint/compat, @ethereumjs/mpt, @nomicfoundation/hardhat-chai-matchers, @nomicfoundation/hardhat-ethers, @nomicfoundation/hardhat-network-helpers, @openzeppelin/docs-utils, @openzeppelin/merkle-tree, @openzeppelin/upgrade-safe-transpiler, @openzeppelin/upgrades-core, chai, eslint, eslint-config-prettier, ethers, glob, globals, graphlib
- synthetic-asset-minter/lib/openzeppelin-contracts/contracts/package.json (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 1
- Last updated: 2026-09-16T15:47:50Z
- Last pushed: 2026-11-02T10:02:25Z
- Topics: asset-tokenization, aws, blockchain, chainlink, chainlink-cre, cre, defi, digital-assets, smart-contracts, synthetic-assets, tokenized-funds

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-synthetic-tokenized-fund)
- [README](https://github.com/aws-samples/sample-synthetic-tokenized-fund/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-synthetic-tokenized-fund/issues)
- [Releases](https://github.com/aws-samples/sample-synthetic-tokenized-fund/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
