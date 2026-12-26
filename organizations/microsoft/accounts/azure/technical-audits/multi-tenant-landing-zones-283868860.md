# Azure/Multi-tenant-Landing-Zones

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Multi-tenant-Landing-Zones
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T00:38:51+00:00

## Project purpose

This repo will house an indevelopment solution for multi-tenant Azure landing zones.

## Why this project is used

Reference architecture and reference implementation for a multi-tenant configuration approach to Azure Landing Zones

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

- Security on workflows and pipeline: As Github does not currently offer a way to seperate secrets from repositories - this means anyone with contributor access to your repository can potentially create a workflow that uses your secret. Github enterprise can do secrets on organization level or on repository level only. Be aware of this when you design and think around how you will mana
- Security on workflows and pipeline: Azure DevOps provides pipeline security which currently are more granular.
- Current known limitations: AzGovViz and Mermaid diagrams - The AzGovViz scanner together with the action compile mermaid diagram sometimes hangs and stops responding in pipelines. This will cause the workflow to execute for a very long time before terminating.
- Current known limitations: - New subscription workflow is currently only mocked as a demo on how to enable subscription democratization as code - regardsless of licensing model (EA, CSP, PAYG).
- Current known limitations: - Uploading and approving artifacts of type scripts/DSC/Dashboards: As these would normally require additionally testing or it's own validation process - we have left the upload part out from Upload-Artifacts.ps1. If your workflow will upload these to storage dirctly, you could choose to implement it directly here.

## Evidence and provenance

- README: https://github.com/Azure/Multi-tenant-Landing-Zones/blob/main/README.md
- README SHA: a1bae5924fa5e8ea48c93638f09c01987ad2c8fe
- Manifests: Actions/Arm-ttk/Dockerfile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: c21b4956683729b4cb9fbbda39a148c49c0ca7af312320f51a004748ad3e5d9f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
