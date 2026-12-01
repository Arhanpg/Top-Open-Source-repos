# Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners](https://github.com/Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners/blob/main/README.md)
- README blob SHA: 02df0b956541ad9b44bd98329ef2837ce2cb1da8
- README bytes captured: 53288
- README truncated at capture limit: False
- Repository ID: 772972752
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Terraform Azure Verified Pattern Module for CI CD Agents and Runners

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T14:58:36+00:00

### Short excerpt (up to 300 words)

> Deploys Azure DevOps Agents Description: The installation ID **Important**: Before using UAMI

### README headings

- Azure Verified Module for CI/CD Agents and Runners
- Features
- Authentication Methods
- Prerequisites for UAMI Authentication
- Setup Options
- Example Usage
- Azure DevOps with UAMI Authentication
- Using Existing UAMI (Recommended)
- Creating New UAMI (Requires Manual Azure DevOps Setup)
- Azure DevOps with PAT Authentication
- GitHub Runners with PAT Authentication
- Required permissions
- Azure (the deployer that runs `terraform apply`)
- Azure (the User Assigned Managed Identity used by the agents/runners at runtime)
- Azure DevOps (UAMI authentication only)
- 1. Add the UAMI to the Azure DevOps organization as a service principal with
- the Basic ("express") license.
- 2. Grant the UAMI the Administrator role on the organization-level agent
- pool. The lower-privilege Service Account role only permits an already-
- registered agent to create sessions and listen for jobs; it does not
- grant the Manage permission needed to register a new agent. Because
- this module's containers are ephemeral and call POST /_apis/distributed
- task/pools/{poolId}/agents on every start, Administrator is the lowest
- built-in role that works. (A custom role with just Manage added to
- Service Account would be tighter, but is not Terraformable today.)
- Pipeline-level authorization
- GitHub (PAT or GitHub App authentication)
- Requirements
- Resources
- Required Inputs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Deploys Azure DevOps Agents

### Getting started and usage: <a name="input_version_control_system_github_application_installation_id"></a> [version\_control\_system\_github\_application\_installation\_id](#input\_version\_control\_system\_github\_application\_installation\_id)

> Description: The installation ID

### Technology and requirements: Prerequisites for UAMI Authentication

> **Important**: Before using UAMI

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 112,657 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 42
- Forks at capture: 33
- Last updated: 2026-10-23T13:33:26Z
- Last pushed: 2026-11-27T17:48:41Z
- Topics: avm, azure-verified-modules

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners)
- [README](https://github.com/Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners/blob/main/README.md)
- [Issues](https://github.com/Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners/issues)
- [Releases](https://github.com/Azure/terraform-azurerm-avm-ptn-cicd-agents-and-runners/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
