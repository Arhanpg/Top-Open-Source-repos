# microsoft/Azure-Lab-Services-Retirement-Scripts

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/Azure-Lab-Services-Retirement-Scripts
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-23T20:09:21+00:00

## Project purpose

This repository provides a set of automation scripts to help Azure Lab Services customers efficiently prepare for and complete their service retirement workflows. The scripts are designed to streamline bulk cleanup, resource validation, and deprovisioning tasks, reducing manual effort and simplifying the overall offboarding process.

## Why this project is used

This repository provides a set of automation scripts to help Azure Lab Services customers efficiently prepare for and complete their service retirement workflows. The scripts are designed to streamline bulk cleanup, resource validation, and deprovisioning tasks, reducing manual effort and simplifying the overall offboarding process.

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

- 1. Get-AzLabServicesUsage.ps1: **Purpose**: Comprehensive reporting on Azure Lab Services usage across all labs.
- 1. Get-AzLabServicesUsage.ps1: - Reports VM utilization metrics (percentage of VMs assigned)
- 1. Get-AzLabServicesUsage.ps1: - Measures user engagement (percentage of active users)
- 1. Get-AzLabServicesUsage.ps1: - Provides detailed lab configuration information
- 1. Get-AzLabServicesUsage.ps1: - Multiple detail levels for different reporting needs
- 1. Get-AzLabServicesUsage.ps1: - -DetailLevel: Controls report detail level (1-4, default: 4)
- 1. Get-AzLabServicesUsage.ps1: - Level 1: Basic labs overview with assigned VMs info
- 1. Get-AzLabServicesUsage.ps1: - Level 2: Adds user quota summaries

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/Azure-Lab-Services-Retirement-Scripts/blob/main/README.md
- README SHA: 4c8142ab41d2b0bacf10b746ec5a2173cc254bd5
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: a6cc365f743f6e74e61279c57afc9be2723ba3cd2c886515213e5c2b4bd17890

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
