# aws-samples/sample-digital-asset-delivery-vs-payment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-digital-asset-delivery-vs-payment](https://github.com/aws-samples/sample-digital-asset-delivery-vs-payment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-digital-asset-delivery-vs-payment/blob/main/README.md)
- README blob SHA: eedaad97f21ee1817e5a7f9c7a75a7d71d59323f
- README bytes captured: 6072
- README truncated at capture limit: False
- Repository ID: 1274551060
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:22:48+00:00

### Short excerpt (up to 300 words)

> **Atomic Settlement** — Both forge install foundry-rs/forge-std OpenZeppelin/openzeppelin-contracts AWS CLI configured with See CONTRIBUTING for more

### README headings

- ClearSettle — DvP Settlement Accelerator
- Target Use Cases
- Key Features
- Trade Flow
- AWS Services Used
- Quick Start
- Prerequisites
- 1. Configure contracts
- Install Solidity dependencies (forge-std and OpenZeppelin)
- Copy and fill in environment variables
- Edit .env: set PRIVATE_KEY, and optionally ETHERSCAN_API_KEY
- SEPOLIA_RPC_URL defaults to a free public endpoint — no API key needed
- Run tests to verify everything compiles and passes
- 2. Deploy everything (contracts + AWS backend)
- From repo root — deploys contracts to Sepolia, then builds and deploys the SAM backend
- 3. Configure & run the frontend
- Writes frontend/.env.local from CloudFormation outputs and deployments.json
- 4. Create the demo user
- 5. Run the demo
- License
- Security
- Contributors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Key Features

> **Atomic Settlement** — Both

### Getting started and usage: Install Solidity dependencies (forge-std and OpenZeppelin)

> forge install foundry-rs/forge-std OpenZeppelin/openzeppelin-contracts

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Solidity | 110,776 |
| TypeScript | 85,025 |
| Python | 43,392 |
| Shell | 23,507 |
| JavaScript | 614 |
| HTML | 392 |
| CSS | 59 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- frontend/package.json (capture: captured) — dependency clues: @rainbow-me/rainbowkit, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, autoprefixer, aws-amplify, postcss, react, react-dom, react-router-dom, tailwindcss, typescript, viem, vite, vitest, wagmi
- aws-backend/cdk/package.json (capture: captured) — dependency clues: @types/node, aws-cdk, aws-cdk-lib, constructs, source-map-support, ts-node, typescript
- aws-backend/src/python/requirements.txt (capture: captured) — dependency clues: boto3, web3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 2
- Last updated: 2026-11-25T12:46:29Z
- Last pushed: 2026-09-10T11:35:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-digital-asset-delivery-vs-payment)
- [README](https://github.com/aws-samples/sample-digital-asset-delivery-vs-payment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-digital-asset-delivery-vs-payment/issues)
- [Releases](https://github.com/aws-samples/sample-digital-asset-delivery-vs-payment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
