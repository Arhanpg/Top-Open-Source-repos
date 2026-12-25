# Azure/KeyVault-Secrets-Rotation-Template-PowerShell

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/KeyVault-Secrets-Rotation-Template-PowerShell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:19:44+00:00

## Project purpose

Functions regenerate individual key (alternating between two keys) in [ServiceType] and add regenerated key to Key Vault as new version of the same secret.

## Why this project is used

Template to create Azure Function for secrets rotation in PowerShell

## Core features

- Rotation function for [ServiceType] key triggered by Event Grid (AKV[ServiceType]Rotation): Rotation function for [ServiceType] key triggered by Event Grid (AKV[ServiceType]Rotation)
  - Evidence: README.md#Features
- Rotation function for [ServiceType] key triggered by HTTP call (AKV[ServiceType]RotationHttp): Rotation function for [ServiceType] key triggered by HTTP call (AKV[ServiceType]RotationHttp)
  - Evidence: README.md#Features
- ARM template for function deployment with secret deployment (optional): ARM template for function deployment with secret deployment (optional)
  - Evidence: README.md#Features
- ARM template for adding [ServiceType] key to existing function with secret deployment (optional): ARM template for adding [ServiceType] key to existing function with secret deployment (optional)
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
- Getting Started: * $secret.Tags["CredentialId"] - [ServiceType] credential id
- Getting Started: * $secret.Tags["ProviderAddress"] - [ServiceType] Resource Id
- Getting Started: You can create new secret with above tags and [ServiceType] key as value or add those tags to existing secret with [ServiceType] key. For automated rotation expiry date will also be required - key vault triggers 'SecretNearExpiry' event 30 days before expiry.
- Getting Started: There are two available functions performing same rotation:
- Getting Started: * AKV[ServiceType]Rotation - event triggered function, performs [ServiceType] key rotation triggered by Key Vault events. In this setup Near Expiry event is used which is published 30 days before expiration
- Getting Started: * AKV[ServiceType]RotationHttp - on-demand function with KeyVaultName and Secret name as parameters

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/KeyVault-Secrets-Rotation-Template-PowerShell/blob/main/README.md
- README SHA: 1bf6650fe0a41c14d4e1765f6583d129b867c46d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 63344379ac7caccd7788f24a3c5d0a532e1a6d3b583a961074ebcfcd0bbfbc0d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
