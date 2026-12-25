# Azure/KeyVault-Secrets-Rotation-AADApp-PowerShell

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/KeyVault-Secrets-Rotation-AADApp-PowerShell
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:50:33+00:00

## Project purpose

Functions regenerate individual key (alternating between two keys) in AAD App client secret and add regenerated client secret to Key Vault as new version of the same secret.

## Why this project is used

Azure function for rotation of AAD App Client Secrets with Key Vault

## Core features

- Rotation function for AAD App client secret triggered by Event Grid (AKVAADAppClientSecretRotation): Rotation function for AAD App client secret triggered by Event Grid (AKVAADAppClientSecretRotation)
  - Evidence: README.md#Features
- Rotation function for AAD App client secret key triggered by HTTP call (AKVAADAppClientSecretRotationHttp): Rotation function for AAD App client secret key triggered by HTTP call (AKVAADAppClientSecretRotationHttp)
  - Evidence: README.md#Features
- ARM template for function deployment with secret deployment (optional): ARM template for function deployment with secret deployment (optional)
  - Evidence: README.md#Features
- ARM template for adding AAD App client secret to existing function with secret deployment (optional): ARM template for adding AAD App client secret to existing function with secret deployment (optional)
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

- Installation: 1. Install function with template for AAD App client secret
- Installation: 1. Add permissions using Graph API to Azure Function to generate client secrets in AAD App
- Installation: ARM templates available:
- Installation: * Secrets rotation Azure Function and configuration deployment template - it creates and deploys function app and function code, creates necessary permissions, Key Vault event subscription for Near Expiry Event for individual secret (secret name can be provided as parameter)
- Installation: * Add event subscription to existing Azure Function deployment template - function can be used for multiple services for rotation. This template creates new event subscription for secret and necessary permissions to existing function
- Installation: Steps to add Graph API permissions to Azure Function:
- Installation: > To provide Graph API Permission you need to be Global Administrator in Azure Active Directory
- Installation: Connect-MgGraph -TenantId $TenantID

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/KeyVault-Secrets-Rotation-AADApp-PowerShell/blob/main/README.md
- README SHA: 40edf40cc4bc4790ebc6dab4e385db9327d5f63e
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 817a706aa26af5aa8aae35704bfb07fc9390287c2a21cc0ea2fcba325417facb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
