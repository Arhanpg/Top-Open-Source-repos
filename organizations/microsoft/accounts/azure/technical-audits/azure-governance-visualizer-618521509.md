# Azure/Azure-Governance-Visualizer

- Company: Microsoft
- Account: Azure
- Repository: https://github.com/Azure/Azure-Governance-Visualizer
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T03:09:27+00:00

## Project purpose

_Do you want to get granular insights on your technical Azure Governance implementation and document it in CSV, HTML, Markdown, and JSON?_

## Why this project is used

Azure Governance Visualizer aka AzGovViz is a PowerShell script that captures Azure Governance related information such as Azure Policy, RBAC (a lot more) by polling Azure ARM, Storage and Microsoft Graph APIs.

## Core features

- **Hierarchy of Azure Management Groups**: **Hierarchy of Azure Management Groups**
  - Evidence: README.md#Features
- Builds a visual hierarchy of your Management Group setup including counts on linked Azure subscriptions, Azure Policy assignments, scoped policy/set definitions: Builds a visual hierarchy of your Management Group setup including counts on linked Azure subscriptions, Azure Policy assignments, scoped policy/set definitions and role assignments per Management Group
  - Evidence: README.md#Features
- **Azure Policy**: **Azure Policy**
  - Evidence: README.md#Features
- Custom policy definitions: Custom policy definitions
  - Evidence: README.md#Features
- Scope information: Scope information
  - Evidence: README.md#Features
- Policy effect: Policy effect
  - Evidence: README.md#Features
- If policy effect is DeployIfNotExists (DINE) will show the specified Azure RBAC role: If policy effect is DeployIfNotExists (DINE) will show the specified Azure RBAC role
  - Evidence: README.md#Features
- List of assignments: List of assignments
  - Evidence: README.md#Features
- Usage in custom PolicySet definitions: Usage in custom PolicySet definitions
  - Evidence: README.md#Features
- System metadata 'createdOn, createdBy, updatedOn, updatedBy' ('createdBy', 'updatedBy' identity is fully resolved): System metadata 'createdOn, createdBy, updatedOn, updatedBy' ('createdBy', 'updatedBy' identity is fully resolved)
  - Evidence: README.md#Features
- Orphaned custom policy definitions: Orphaned custom policy definitions
  - Evidence: README.md#Features
- List of custom policy definitions that matches the following criteria:: List of custom policy definitions that matches the following criteria:
  - Evidence: README.md#Features
- Policy definition is not used in any custom PolicySet definition: Policy definition is not used in any custom PolicySet definition
  - Evidence: README.md#Features
- No policy assignment exists for the policy definition: No policy assignment exists for the policy definition
  - Evidence: README.md#Features
- Custom PolicySet definitions: Custom PolicySet definitions
  - Evidence: README.md#Features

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

- Security: &#9995; **Take care**: Azure Governance Visualizer creates very detailed information about your Azure Governance setup. In your organization's best interest the **outputs should be protected from not authorized access!**
- Security: &#9757; **Be aware**: Any _member_ user of the tenant can execute/run the script against the Management Group (and below) if the _member_ user has the Azure RBAC role 'Reader' assigned at management froup (this of course also applies for the root Management Group). More important: also _guest_ users can execute/run the script if your tenant is not 
- Security: 🛡️ **Collaborate with the security team**: Azure Defender for Cloud may alert Azure Governance Visualizer resource queries as suspicious activity:
- Known issues: Working with Git and Windows cloning from your AzDO repository you may experience the following error:
- Known issues: fatal: cannot create directory at 'output/JSON_...': Filename too long
- Known issues: To work around that issue you may want to enable longpaths support.
- Known issues: **Note the caveats!**
- Known issues: git config --system core.longpaths true

## Evidence and provenance

- README: https://github.com/Azure/Azure-Governance-Visualizer/blob/master/README.md
- README SHA: 0b0960ac248fcc29486802b15eb011640d4157a9
- Manifests: .devcontainer/Dockerfile
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: feb3fea1ab60664f245d1a17ccd658a7c02559ff6d68ec3a09df101b71154301

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
