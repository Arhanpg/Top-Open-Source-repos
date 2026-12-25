# Azure/KeyVault-Secrets-Rotation-Redis-PowerShell

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/KeyVault-Secrets-Rotation-Redis-PowerShell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:16:48+00:00

## Project purpose

Functions regenerate individual key (alternating between two keys) in Redis and add regenerated key to Key Vault as new version of the same secret.

## Why this project is used

Azure function for rotation of Redis keys with Key Vault

## Core features

- Rotation function for Redis key triggered by Event Grid (AKVRedisRotation): Rotation function for Redis key triggered by Event Grid (AKVRedisRotation)
  - Evidence: README.md#Features
- Rotation function for Redis key triggered by HTTP call (AKVRedisRotationHttp): Rotation function for Redis key triggered by HTTP call (AKVRedisRotationHttp)
  - Evidence: README.md#Features
- ARM template for function deployment with secret deployment (optional): ARM template for function deployment with secret deployment (optional)
  - Evidence: README.md#Features
- ARM template for adding Redis key to existing function with secret deployment (optional): ARM template for adding Redis key to existing function with secret deployment (optional)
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
- Getting Started: * $secret.Tags["CredentialId"] - Redis credential id (Primary, Secondary)
- Getting Started: * $secret.Tags["ProviderAddress"] - Redis Resource Id
- Getting Started: You can create new secret with above tags and Redis key as value or add those tags to existing secret with Redis key. For automated rotation expiry date will also be required - key vault triggers 'SecretNearExpiry' event 30 days before expiry.
- Getting Started: There are two available functions performing same rotation:
- Getting Started: * AKVRedisRotation - event triggered function, performs Redis key rotation triggered by Key Vault events. In this setup Near Expiry event is used which is published 30 days before expiration
- Getting Started: * AKVRedisRotationHttp - on-demand function with KeyVaultName and Secret name as parameters

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/KeyVault-Secrets-Rotation-Redis-PowerShell/blob/main/README.md
- README SHA: 7dcb577f10cdd77f9faabe8701443f620185998d
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 99d09d15ba1501f78709b4a5a14504401fb8b5e33cba0e5a9d4db7e379aee2b6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
