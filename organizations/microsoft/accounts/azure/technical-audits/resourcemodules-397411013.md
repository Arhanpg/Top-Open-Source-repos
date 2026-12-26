# Azure/ResourceModules

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/ResourceModules
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-26T19:22:02+00:00

## Project purpose

**CARML evolved to and has been rebranded as the Bicep version of Azure Verified Modules (AVM).** AVM is a straight-line successor of CARML, the next evolutionary step. A lot of CARML’s principles and architecture decisions have formed the basis for AVM.

## Why this project is used

This repository includes a CI platform for and collection of mature and curated Bicep modules. The platform supports both ARM and Bicep and can be leveraged using GitHub actions as well as Azure DevOps pipelines.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: PowerShell, Bicep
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

- Platform: |--------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
- Platform: | Update API Specs file | [](https://github.com/Azure/ResourceModules/actions/workflows/platform.apiSpecs.yml) |
- Platform: | Assign Pull Request to Author | [](https://github.com/Azure/ResourceModules/actions/workflows/platform.assignPrToAuthor.yml) |
- Platform: | Test - ConvertTo-ARMTemplate.ps1 | [](https://github.com/Azure/ResourceModules/actions/workflows/platform.convertToArmTemplate.tests.yml) |
- Platform: | Clean up deployment history | [](https://github.com/Azure/ResourceModules/actions/workflows/platform.deployment.history.cleanup.yml) |
- Platform: | Library PSRule pre-flight validation | [](https://github.com/Azure/ResourceModules/actions/workflows/platform.librarycheck.psrule.yml) |
- Platform: | Broken Links Check | [](https://github.com/Azure/ResourceModules/actions/workflows/platform.linkcheck.yml) |
- Platform: | Linter (audit) | /badge.svg) |

## Evidence and provenance

- README: https://github.com/Azure/ResourceModules/blob/main/README.md
- README SHA: ae81aa87f5062f1e5c049849c66cc136ad6904fd
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 380d5592647b24ba5b521c09abb8c83ddc2a2ad0e2f51bb899db39561b33f402

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
