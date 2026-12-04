# aws-samples/bank-transfer-blockchain-reinvent2019-workshop

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/bank-transfer-blockchain-reinvent2019-workshop](https://github.com/aws-samples/bank-transfer-blockchain-reinvent2019-workshop)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/bank-transfer-blockchain-reinvent2019-workshop/blob/master/README.md)
- README blob SHA: 93aa70357f00d46854257509159d5da07e9dbb4e
- README bytes captured: 62470
- README truncated at capture limit: False
- Repository ID: 225433124
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A workshop which builds an interbank transfer solution using Amazon Managed Blockchain

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T09:23:45+00:00

### Short excerpt (up to 300 words)

> docker exec -e "CORE_PEER_TLS_ENABLED=true" The following are prerequisites Navigate to the EC2

### README headings

- Build an Interbank Transfer Solution Using Amazon Managed Blockchain
- Part 0 - Prerequisites and Environment Setup
- Creating a Network, Member and Node
- Part 1 - Setting Cloud9 Environment
- Part 2 - Deploy Chaincode on a Private Channel
- Open Your Cloud9 Instance and Check your Environment Variables
- Create Private Channel Configuration
- Create a Channel
- Join Your Peer to the Channel
- Deploying Chaincode
- Copy Chaincode to GOPATH
- Add a Symlink to GOPATH
- Download Dependencies
- Deploy the Bank Chaincode
- Set $BANKCHAINCODENAME to the name of your bank
- Install the Chaincode on the Peer
- Instantiate the Bank Chaincode
- Create a New Account (Invoke Chaincode)
- Query that Account (Query Chaincode)
- Create a Second Account
- Transfer Between Accounts
- Query account 0000002 and confirm the transfer was successful
- Examine the Historical State of an Account
- Foreign Exchange and Interbank Transfer
- Install the ForexChaincode
- Initialize the ForexChaincode
- Make a Forex Pair for USD to GBP
- Query the Pair
- Perform Transfers
- Interbank Transfer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the Chaincode on the Peer

> docker exec -e "CORE_PEER_TLS_ENABLED=true"

### Technology and requirements: Part 0 - Prerequisites and Environment Setup

> The following are prerequisites

### Limitations and security: Open the Security Group To Allow 8080 and 8081 From Your IP to the Cloud9 Instance

> Navigate to the EC2

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 45,782 |
| JavaScript | 31,191 |
| Python | 23,883 |
| TypeScript | 16,836 |
| Shell | 16,490 |
| HTML | 3,609 |
| CSS | 1,201 |
| Perl | 772 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- api/package.json (capture: captured) — dependency clues: aws-sdk, body-parse, body-parser, cookie-parser, cors, express, fabric-ca-client, fabric-client, log4js, uuid, ws
- events/package.json (capture: captured) — dependency clues: aws-sdk, body-parse, body-parser, cookie-parser, cors, express, fabric-ca-client, fabric-client, log4js, uuid, ws
- ui/package.json (capture: captured) — dependency clues: @angular-devkit/build-angular, @angular/animations, @angular/cli, @angular/common, @angular/compiler, @angular/compiler-cli, @angular/core, @angular/forms, @angular/language-service, @angular/platform-browser, @angular/platform-browser-dynamic, @angular/router, @types/jasmine, @types/jasminewd2, @types/node, codelyzer, jasmine-core, jasmine-spec-reporter, karma, karma-chrome-launcher

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 37
- Forks at capture: 21
- Last updated: 2025-04-14T05:42:17Z
- Last pushed: 2022-09-08T17:02:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/bank-transfer-blockchain-reinvent2019-workshop)
- [README](https://github.com/aws-samples/bank-transfer-blockchain-reinvent2019-workshop/blob/master/README.md)
- [Issues](https://github.com/aws-samples/bank-transfer-blockchain-reinvent2019-workshop/issues)
- [Releases](https://github.com/aws-samples/bank-transfer-blockchain-reinvent2019-workshop/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
