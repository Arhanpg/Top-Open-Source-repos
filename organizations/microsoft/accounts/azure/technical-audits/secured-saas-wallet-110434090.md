# Azure/Secured-SaaS-Wallet

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Secured-SaaS-Wallet
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:08:48+00:00

## Project purpose

The project consists of the infrastructure Core modules needed for implementing a SaaS cryptocurrency virtual wallet. This project has the following modules:

## Why this project is used

Core modules for SaaS crypto-currency virtual wallet

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: C#, PowerShell, CSS, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: WalletSample/WalletApp/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js, WalletSample/WalletApp/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js, Blockchain/EthereumAccount.cs, Blockchain/IBlockchainAccount.cs

## Setup and usage

- Installation: The project contains three components:
- Installation: 1. Blockchain - Blockchain (Currently only Ethereum implementation) related functionality
- Installation: 2. Communication - Communication pipeline between micro-services.
- Installation: 3. Cryptography - Provides functionality for saving the users secrets (private keys) and for securing the micro-services communication pipeline
- Installation: To consume, clone the repository and add the projects as dependencies.

## Limitations and caveats

- Known Issues: * Getting 'access denied' when the script trys to set a new secret into KeyVault: wrong object id was entered. refer to the pre-requisites step and make sure you are using the correct object id.

## Evidence and provenance

- README: https://github.com/Azure/Secured-SaaS-Wallet/blob/master/README.md
- README SHA: 596b310997412f7c6d7e4c92b9143dda07302dec
- Manifests: none
- Sampled source files: WalletSample/WalletApp/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js, WalletSample/WalletApp/wwwroot/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js, Blockchain/EthereumAccount.cs, Blockchain/IBlockchainAccount.cs
- Git tree state: captured
- Evidence fingerprint: f2aa801851fbfb6161993e7b11b8ca977cf681370d41747721e4dbd1b3141cc7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
