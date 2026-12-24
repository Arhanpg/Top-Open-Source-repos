# microsoft/AzureADGraphApps

- Company: Microsoft
- Account: microsoft
- Repository: https://github.com/microsoft/AzureADGraphApps
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T09:12:01+00:00

## Project purpose

This PowerShell script lists applications in your tenant that use permissions for Azure AD Graph. Azure AD Graph will be retired soon.

## Why this project is used

These are the applications which are using Azure AD Graph permissions in your tenant.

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

- Usage: The command below will create a csv of all the apps in the tenant that rely on the Azure AD Graph.
- Usage: .\Get-AzureADGraphApps.ps1 | Export-Csv .\aadgraphapps.csv -NoTypeInformation

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/microsoft/AzureADGraphApps/blob/main/README.md
- README SHA: 9a3c792da3eb0293d8426a478a0920a596d94ee9
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 6eb1b4630a4978bd356f688fcfedaf10413edf55d1ff528fd32a3d18ba3987bb

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
