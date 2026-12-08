# aws-samples/sample-amb-fabric-migration-tools

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amb-fabric-migration-tools](https://github.com/aws-samples/sample-amb-fabric-migration-tools)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amb-fabric-migration-tools/blob/main/README.md)
- README blob SHA: 84ca71c8c3949e08019f1a404c8b4a266a7f340f
- README bytes captured: 47411
- README truncated at capture limit: False
- Repository ID: 1457080227
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code for migrating Hyperledger Fabric ledger data off Amazon Managed Blockchain: extract state, history and private data, validate it, and load it into Fabric, PostgreSQL or DynamoDB, or re-broadcast the original blocks. *Not an official AWS tool or service*

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T05:29:58+00:00

### Short excerpt (up to 300 words)

> git clone https://github.com/aws-samples/sample-amb-fabric-migration-tools.git cd AMB Fabric (1.2 / **Node.js 22+** and npm

### README headings

- AMB Fabric migration tools
- Disclaimer
- Which tool do I need?
- Start here
- Documentation
- Prerequisites
- AMB network access
- MSP keystore
- Find which key matches your cert
- Delete non-matching keys
- Installation
- Quick start
- 1. Set up environment
- Auto-discover network IDs, endpoints, and set all env vars
- 2. Discover
- 3. Extract
- The heap ceiling can only be set as the process starts, and extraction
- refuses to run unless it is twice --memory-limit (docs/tuning.md#heap-size)
- Several channels on several cores
- Extending an extraction to a later height
- 1. While the source is live: discover and extract as above (this can take hours).
- 2. Stop writes to the source, then record the new heights in the same output directory:
- 3. Walk only the blocks above the extraction's height:
- 4. Validate
- 5. Generate replay config
- 6. Replay
- To another Fabric network (chaincode adapter)
- To PostgreSQL
- Reading the replay outcome
- 7. Verify

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> git clone https://github.com/aws-samples/sample-amb-fabric-migration-tools.git cd

### Architecture and design: Architecture

> AMB Fabric (1.2 /

### Technology and requirements: Prerequisites

> **Node.js 22+** and npm

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 2,647,300 |
| JavaScript | 14,663 |
| Shell | 8,149 |
| Dockerfile | 464 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- package.json (capture: captured) — dependency clues: @aws-sdk/client-dynamodb, @aws-sdk/client-managedblockchain, @aws-sdk/lib-dynamodb, @eslint/js, @grpc/grpc-js, @hyperledger/fabric-gateway, @types/jest, @types/node, @types/pg, commander, eslint, fabric-ca-client, fabric-common, fabric-contract-api, fabric-protos, jest, level, pg, pg-connection-string, pino
- rebroadcast/package.json (capture: captured) — dependency clues: @grpc/grpc-js, @hyperledger/fabric-protos, @types/google-protobuf, @types/jest, @types/node, commander, google-protobuf, jest, ts-jest, typescript
- rebroadcast/orderer-patch/Dockerfile (capture: captured)
- sample/chaincode/consortium_ledger/go.mod (capture: captured) — dependency clues: github.com/hyperledger/fabric-chaincode-go, github.com/hyperledger/fabric-contract-api-go
- sample/chaincode/sample_assets/go.mod (capture: captured) — dependency clues: github.com/hyperledger/fabric-chaincode-go, github.com/hyperledger/fabric-contract-api-go
- sample/chaincode/trade_registry/go.mod (capture: captured) — dependency clues: github.com/hyperledger/fabric-chaincode-go, github.com/hyperledger/fabric-contract-api-go

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-18T16:53:11Z
- Last pushed: 2026-11-19T18:54:25Z
- Topics: amazon-managed-blockchain, aws-samples, blockchain, chaincode, data-migration, dynamodb, hyperledger-fabric, ledger, migration, postgresql, private-data, sample-code, typescript

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amb-fabric-migration-tools)
- [README](https://github.com/aws-samples/sample-amb-fabric-migration-tools/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amb-fabric-migration-tools/issues)
- [Releases](https://github.com/aws-samples/sample-amb-fabric-migration-tools/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
