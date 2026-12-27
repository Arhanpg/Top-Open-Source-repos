# microsoft/ActiveDirectoryTierModel

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/ActiveDirectoryTierModel
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T13:25:15+00:00

## Project purpose

Declarative PowerShell framework to deploy and audit an Active Directory Tier Model (OUs, Groups, Users, ACL Delegations, GPOs, ADMX, MSA/gMSA/dMSA Permissions, Windows LAPS Permissions) from a single version-controlled JSON configuration file. Supports idempotent re-runs, drift detection, and reproducible builds via pinned dependency versions.

## Why this project is used

Deployment of an Active Directory Tier Model structure to support Tier 0, Tier 1, and Tier 2 objects.

## Core features

- ✅ **86/86** production PowerShell files in the product surface counted: 2 root *-TierModel.ps1, 82 under modules\, and 2 under optional\; CI coverage measures t: ✅ **86/86** production PowerShell files in the product surface counted: 2 root *-TierModel.ps1, 82 under modules\, and 2 under optional\; CI coverage measures the CI-scoped 82-file module population
  - Evidence: README.md#Test Coverage Highlights
- ✅ **1,994 / 1,994** automated test cases passing — 0 failures (Pester 5.9.0, 2026-09-08): ✅ **1,994 / 1,994** automated test cases passing — 0 failures (Pester 5.9.0, 2026-09-08)
  - Evidence: README.md#Test Coverage Highlights
- ✅ **87.63%** overall Pester-measured command coverage across the CI-scoped 82-file module population (aggregate clears the 80% CI gate; the gate is not per-file: ✅ **87.63%** overall Pester-measured command coverage across the CI-scoped 82-file module population (aggregate clears the 80% CI gate; the gate is not per-file)
  - Evidence: README.md#Test Coverage Highlights

## Technology stack

- Languages: Unknown / not established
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

- 🚀 Getting Started: - **Quick Deployment Guide** - Fast-track deployment for experienced administrators
- 🚀 Getting Started: - **Detailed Deployment Guide** - Step-by-step deployment with explanations
- 🚀 Getting Started: - **FAQ** - Frequently asked questions covering upgrades, migration from previous versions, troubleshooting, and Sentinel integration

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/ActiveDirectoryTierModel/blob/main/README.md
- README SHA: ea920eb9d9ceba651d9ccf27672d79b6deb343e7
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 8f21325bbe023bf1f3d708cbbb12ceef9a87445ec3f270c141f99c5927c6b82e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
