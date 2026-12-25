# Azure/KeyVault-Secrets-Rotation-StorageAccount-PowerShell

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/KeyVault-Secrets-Rotation-StorageAccount-PowerShell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:18:16+00:00

## Project purpose

Functions regenerate individual key (alternating between two keys) in Storage Account and add regenerated key to Key Vault as new version of the same secret.

## Why this project is used

Azure function for rotation of Storage Account keys with Key Vault

## Core features

- Rotation function for StorageAccount key triggered by Event Grid (AKVStorageAccountRotation): Rotation function for StorageAccount key triggered by Event Grid (AKVStorageAccountRotation)
  - Evidence: README.md#Features
- Rotation function for Storage Account key triggered by HTTP call (AKVStorageAccountRotationHttp): Rotation function for Storage Account key triggered by HTTP call (AKVStorageAccountRotationHttp)
  - Evidence: README.md#Features
- ARM template for function deployment with secret deployment (optional): ARM template for function deployment with secret deployment (optional)
  - Evidence: README.md#Features
- ARM template for adding storage account key to existing function with secret deployment (optional): ARM template for adding storage account key to existing function with secret deployment (optional)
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
- Getting Started: * $secret.Tags["CredentialId"] - Storage Account credential id (i.e. key1/key2)
- Getting Started: * $secret.Tags["ProviderAddress"] - Storage Account Resource Id
- Getting Started: You can create new secret with above tags and Storage Account key as value or add those tags to existing secret with Storage Account key. For automated rotation expiry date will also be required - key vault triggers 'SecretNearExpiry' event 30 days before expiry.
- Getting Started: There are two available functions performing rotation:
- Getting Started: * AKVStorageAccountRotation - event triggered function, performs storage account key rotation triggered by Key Vault events. In this setup Near Expiry event is used which is published 30 days before expiration
- Getting Started: * AKVStorageAccountRotationHttp - on-demand function with KeyVaultName and Secret name as parameters

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/KeyVault-Secrets-Rotation-StorageAccount-PowerShell/blob/main/README.md
- README SHA: ad057f40b199ca3f253e950c436d64da70910c99
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 713524fd0bbbb13042dcccac1267779d8c75d8b63fb65417e4de32e9468153d4

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
