# Azure/relational-infrastructure

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/relational-infrastructure](https://github.com/Azure/relational-infrastructure)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/relational-infrastructure/blob/main/README.md)
- README blob SHA: c1dda16a3b695d93cdb001945e3840b270df60db
- README bytes captured: 83571
- README truncated at capture limit: False
- Repository ID: 914062965
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AzRI models Azure Terraform IaC like relational databases, cutting code sprawl with concise maps. Built on Azure Verified Modules, it reduces LoC by 55%, enabling 2-3x faster deployments.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T05:37:06+00:00

### Short excerpt (up to 300 words)

> The network_security_rules table names

### README headings

- Azure Relational Infrastructure (AzRI)
- Model Reference
- Locations
- Subscriptions
- Lock Groups
- Resource Groups
- Maintenance Schedules
- Shutdown Schedules
- Virtual Machine Extensions
- Private DNS Zones
- Network Ports
- Network Security Rules
- Example Rule: Deny all traffic to `main` network
- Example Rule: Allow all HTTP/S traffic from `alt` network to `production` subnet on `main` network
- Example Rule: Allow all TCP traffic out from `10.100.0.0/16` space to `app` VM set
- Network Security Groups
- Networks
- Peerings
- Routes
- External Networks
- Virtual Machine Sets
- Virtual Machine Image
- Or, for a custom image:
- image = {
- id = "/subscriptions/12345678..."  # Resource ID of custom/shared image
- }
- Virtual Machine Data Disk Groups
- Image Configuration Options
- Example: Copy Disks from an Existing Managed Disk
- Example: Import Disks from a VHD File

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Limitations and security: Network Security Rules

> The network_security_rules table names

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 303,470 |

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
- Stars at capture: 3
- Forks at capture: 3
- Last updated: 2026-04-16T22:18:40Z
- Last pushed: 2026-04-16T22:18:38Z
- Topics: azapi, azure, azurerm, iac, infrastructure, infrastructure-as-code, relational-model, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/relational-infrastructure)
- [README](https://github.com/Azure/relational-infrastructure/blob/main/README.md)
- [Issues](https://github.com/Azure/relational-infrastructure/issues)
- [Releases](https://github.com/Azure/relational-infrastructure/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
