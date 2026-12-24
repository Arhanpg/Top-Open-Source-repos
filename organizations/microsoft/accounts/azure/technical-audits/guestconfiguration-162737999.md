# Azure/GuestConfiguration

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/GuestConfiguration
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:25:29+00:00

## Project purpose

The GuestConfiguration PowerShell module provides commands that assist authors in creating, testing, and publishing custom content for guest configureation to manage settings inside Azure virtual machines and Arc-enabled servers.

## Why this project is used

PowerShell module for creating, testing, and publishing custom Guest Configuration

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, Shell, Ruby
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/DscResources/MSFT_ChefInSpecResource/install_inspec.sh

## Setup and usage

- Installation: The agent binaries are added to the module
- Installation: when it is published to the PowerShell Gallery.
- Installation: The module will not be functional if it is installed by cloning the GitHub repo.
- Installation: To install from the PowerShell gallery using PowerShellGet
- Installation: run the following command:
- Installation: Install-Module -Name GuestConfiguration -Repository PSGallery

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/Azure/GuestConfiguration/blob/main/README.md
- README SHA: 9d3eddfbd3062b9af2ea174ef4c8e2e08cb503bb
- Manifests: none
- Sampled source files: source/DscResources/MSFT_ChefInSpecResource/install_inspec.sh
- Git tree state: captured
- Evidence fingerprint: 5ea5a0de54ad8f2b354fdfbdddb582c48cf129ad7bacc61b8d62966dee474d61

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
