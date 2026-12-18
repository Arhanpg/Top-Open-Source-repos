# Azure/AzureAD-AppSecretManager

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/AzureAD-AppSecretManager
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-18T00:02:40+00:00

## Project purpose

When deploying an application to Azure, it is very common to register your app in Azure AD and create an application secret. This secret is randomly generated at creation and requires an expiration date with a default value of 6 months. Then everything goes fine until the day when your application secret expires : this will typically break your application with users not being able to authenticate or the app able not being able to call API like Microsoft Graph.

## Why this project is used

Azure AD App Secret Manager automates the rotation of your Azure web sites secrets integrated with user approval and notification in Microsoft Teams

## Core features

No separately supported feature list extracted.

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

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/AzureAD-AppSecretManager/blob/main/README.md
- README SHA: 60ed67f62739f27dd6e28cd74949bf1af415a001
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 44edc137094e55bac174d14ef78a975beefa2c9d422aaa5a36095f839020097e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
