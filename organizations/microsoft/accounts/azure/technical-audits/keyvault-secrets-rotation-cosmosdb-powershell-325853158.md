# Azure/KeyVault-Secrets-Rotation-CosmosDB-PowerShell

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/KeyVault-Secrets-Rotation-CosmosDB-PowerShell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:52:01+00:00

## Project purpose

Functions regenerate individual key (alternating between two keys) in CosmosDB and add regenerated key to Key Vault as new version of the same secret.

## Why this project is used

Azure function for rotation of Cosmos DB keys with Key Vault

## Core features

- Rotation function for CosmosDB key triggered by Event Grid (AKVCosmosDBRotation): Rotation function for CosmosDB key triggered by Event Grid (AKVCosmosDBRotation)
  - Evidence: README.md#Features
- Rotation function for CosmosDB key triggered by HTTP call (AKVCosmosDBRotationHttp): Rotation function for CosmosDB key triggered by HTTP call (AKVCosmosDBRotationHttp)
  - Evidence: README.md#Features
- ARM template for function deployment with secret deployment (optional): ARM template for function deployment with secret deployment (optional)
  - Evidence: README.md#Features
- ARM template for adding CosmosDB key to existing function with secret deployment (optional): ARM template for adding CosmosDB key to existing function with secret deployment (optional)
  - Evidence: README.md#Features

## Technology stack

- Languages: PowerShell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Getting Started: Functions require following information stored in secret as tags:
- Getting Started: * $secret.Tags["ValidityPeriodDays"] - number of days, it defines expiration date for new secret
- Getting Started: * $secret.Tags["CredentialId"] - CosmosDB credential id (Primary, Secondary)
- Getting Started: * $secret.Tags["ProviderAddress"] - CosmosDB Resource Id
- Getting Started: You can create new secret with above tags and CosmosDB key as value or add those tags to existing secret with CosmosDB key. For automated rotation expiry date will also be required - key vault triggers 'SecretNearExpiry' event 30 days before expiry.
- Getting Started: There are two available functions performing same rotation:
- Getting Started: * AKVCosmosDBRotation - event triggered function, performs CosmosDB key rotation triggered by Key Vault events. In this setup Near Expiry event is used which is published 30 days before expiration
- Getting Started: * AKVCosmosDBRotationHttp - on-demand function with KeyVaultName and Secret name as parameters

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/KeyVault-Secrets-Rotation-CosmosDB-PowerShell/blob/main/README.md
- README SHA: 415e2363e8ef00742795e79d015271d2cc58395d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 27d24d08080dff3b7d9609455c34a27eb638d044071d477c23d94de8d4491618

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
