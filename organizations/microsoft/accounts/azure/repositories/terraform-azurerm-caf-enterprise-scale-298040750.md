# Azure/terraform-azurerm-caf-enterprise-scale

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/terraform-azurerm-caf-enterprise-scale](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale/blob/main/README.md)
- README blob SHA: 5e0622f7d000a019fba0a5de5d47d89b2a307dd4
- README bytes captured: 68432
- README truncated at capture limit: False
- Repository ID: 298040750
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Azure landing zones Terraform module

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T17:13:51+00:00

### Short excerpt (up to 300 words)

> The Azure landing zones terraform { required_providers { We recommend starting with The following requirements are

### README headings

- ⚠️THIS MODULE IS DEPRECATED.⚠️
- Migration Path
- Questions?
- Azure landing zones Terraform module
- Overview
- Terraform versions
- Usage
- `main.tf`
- Configure Terraform to set the required AzureRM provider
- version and features{} block.
- Get the current client configuration from the AzureRM provider.
- This is used to populate the root_parent_id variable with the
- current Tenant ID used as the ID for the "Tenant Root Group"
- management group.
- Use variables to customize the deployment
- Declare the Azure landing zones Terraform module
- and provide a base configuration.
- Permissions
- Examples
- Release notes
- Upgrade guides
- Documentation
- Requirements
- Modules
- <a name="module_connectivity_resources"></a> [connectivity\_resources](#module\_connectivity\_resources)
- <a name="module_identity_resources"></a> [identity\_resources](#module\_identity\_resources)
- <a name="module_management_group_archetypes"></a> [management\_group\_archetypes](#module\_management\_group\_archetypes)
- <a name="module_management_resources"></a> [management\_resources](#module\_management\_resources)
- <a name="module_role_assignments_for_policy"></a> [role\_assignments\_for\_policy](#module\_role\_assignments\_for\_policy)
- Required Inputs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> The Azure landing zones

### Features and capabilities: version and features{} block.

> terraform { required_providers {

### Getting started and usage: Usage

> We recommend starting with

### Technology and requirements: Requirements

> The following requirements are

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 470,963 |
| Open Policy Agent | 39,714 |
| PowerShell | 19,431 |
| Shell | 17,903 |
| Go | 5,631 |
| Makefile | 1,572 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- tests/terratest/go.mod (capture: captured) — dependency clues: cloud.google.com/go, cloud.google.com/go/auth, cloud.google.com/go/auth/oauth2adapt, cloud.google.com/go/compute/metadata, cloud.google.com/go/iam, cloud.google.com/go/storage, filippo.io/edwards25519, github.com/Azure/terratest-terraform-fluent, github.com/agext/levenshtein, github.com/apparentlymart/go-textseg/v15, github.com/aws/aws-sdk-go, github.com/bgentry/go-netrc, github.com/boombuler/barcode, github.com/cpuguy83/go-md2man/v2, github.com/davecgh/go-spew, github.com/emicklei/go-restful/v3, github.com/felixge/httpsnoop, github.com/go-errors/errors, github.com/go-logr/logr, github.com/go-logr/stdr

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 959
- Forks at capture: 648
- Last updated: 2026-11-24T23:05:42Z
- Last pushed: 2026-09-15T09:00:35Z
- Topics: azure, azurelandingzone, best-practices, enterprise-scale, management, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale)
- [README](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale/blob/main/README.md)
- [Issues](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale/issues)
- [Releases](https://github.com/Azure/terraform-azurerm-caf-enterprise-scale/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
