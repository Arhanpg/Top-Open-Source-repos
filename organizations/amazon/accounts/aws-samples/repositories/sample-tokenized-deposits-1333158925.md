# aws-samples/sample-tokenized-deposits

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-tokenized-deposits](https://github.com/aws-samples/sample-tokenized-deposits)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-tokenized-deposits/blob/main/README.md)
- README blob SHA: 7b512929273a1c488885c8c517a78e4edae6ff4e
- README bytes captured: 19462
- README truncated at capture limit: False
- Repository ID: 1333158925
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Cross-border tokenized deposits settlement on AWS using Hyperledger Besu, KMS-secured signing, smart contracts, and serverless infrastructure.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T08:02:10+00:00

### Short excerpt (up to 300 words)

> The stages below expand These apply to both All infrastructure in private

### README headings

- Cross-Border Tokenized Deposits Settlement
- Contents
- Solution Architecture
- Token Lifecycle
- How It Works
- 1. CAD Locking (off-chain)
- 2. Minting tCAD (on-chain)
- 3. Auto-transfer CA → MX (on-chain, no human intervention)
- 4. Redemption / Burn (on-chain + off-chain)
- 5. Collateral Management
- 6. Reconciliation
- Key Management (all KMS)
- API Endpoints
- Directory Structure
- Deployment
- Prerequisites
- Automated (recommended)
- Teardown
- Launch Dashboard
- Open http://localhost:5173
- 1. Bootstrap KMS Keys (CDK — first pass)
- 2. Generate Deployer Key + Derive Relayer Address
- 3. Deploy Besu Network
- Edit .env: AWS_ACCOUNT_ID, AWS_REGION (us-west-2), SHARD (any number)
- 4. Deploy Contracts
- 5. Redeploy Application Stack (CDK — full context)
- 6. Verify E2E
- 7. Launch Dashboard (manual .env)
- Security
- Limitations & Known Gaps

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: How It Works

> The stages below expand

### Technology and requirements: Prerequisites

> These apply to both

### Limitations and security: Security

> All infrastructure in private

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 347,300 |
| Shell | 33,102 |
| Solidity | 20,014 |
| Python | 1,080 |
| HTML | 322 |
| JavaScript | 158 |
| CSS | 23 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- besu-private-chain/package.json (capture: captured) — dependency clues: @aws-cdk/aws-dlm, @aws-sdk/client-auto-scaling, @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-ecs, @aws-sdk/client-kms, @aws-sdk/client-route-53, @aws-sdk/client-s3, @aws-sdk/client-ssm, @aws-sdk/util-dynamodb, @types/aws-lambda, @types/bn.js, @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, assert, aws-cdk-lib, aws-sdk, cdk-monitoring-constructs
- tokenized-cash/package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-ec2, @aws-sdk/client-eventbridge, @aws-sdk/client-kms, @aws-sdk/client-sns, @aws-sdk/client-ssm, @aws-sdk/lib-dynamodb, @aws-sdk/util-dynamodb, @types/aws-lambda, @types/jest, @types/node, @types/uuid, asn1js, aws-cdk, aws-cdk-lib, cdk-nag, constructs, esbuild, ethers, jest
- tokenized-cash/web-ui/package.json (capture: captured) — dependency clues: @tailwindcss/vite, @tanstack/react-query, @types/react, @types/react-dom, @vitejs/plugin-react, react, react-dom, react-router-dom, tailwindcss, typescript, viem, vite

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2026-11-01T15:02:43Z
- Last pushed: 2026-11-11T04:17:15Z
- Topics: aws, aws-kms, besu, blockchain, cross-border-payments, cross-border-settlement, deposit-tokens, digital-assets, eip-712, ethereum, fintech, hyperledger-besu, smart-contracts, solidity, tokenized-deposits

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-tokenized-deposits)
- [README](https://github.com/aws-samples/sample-tokenized-deposits/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-tokenized-deposits/issues)
- [Releases](https://github.com/aws-samples/sample-tokenized-deposits/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
