# Azure/terraform-azurerm-diskencrypt

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/terraform-azurerm-diskencrypt](https://github.com/Azure/terraform-azurerm-diskencrypt)
- Default branch: master
- README: [Open upstream README](https://github.com/Azure/terraform-azurerm-diskencrypt/blob/master/README.md)
- README blob SHA: f6cc634ef3768365948fc75e8fe3fa210800462b
- README bytes captured: 4570
- README truncated at capture limit: False
- Repository ID: 147393029
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Module to enable Azure Disk encryption with storing of keys in Azure KeyVault. Azure Disk Encryption (ADE) is a capability that helps you encrypt your Windows and Linux IaaS virtual machine disks. ADE leverages the industry standard BitLocker feature of Windows and the DM-Crypt feature of Linux to provide volume encryption for the OS and data disks. The solution is integrated with Azure Key Vault to help you control and manage the disk-encryption keys and secrets. The solution also ensures that all data on the virtual machine disks are encrypted at rest in your Azure storage.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T17:19:27+00:00

### Short excerpt (up to 300 words)

> module "diskencrypt" { source All the prerequsites can

### README headings

- terraform-azurerm-diskencrypt
- Encrypt an existing  Virtual Machine in Azure
- prerequisites
- Usage
- Test
- Configurations
- Native (Mac/Linux)
- Prerequisites
- Environment setup
- Run test
- Docker
- Prerequisites
- Custom Image
- Authors
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Usage

> module "diskencrypt" { source

### Technology and requirements: prerequisites

> All the prerequsites can

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 4,213 |
| Dockerfile | 1,169 |
| Ruby | 921 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- Gemfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 19
- Forks at capture: 25
- Last updated: 2026-06-15T09:23:05Z
- Last pushed: 2023-03-28T16:45:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/terraform-azurerm-diskencrypt)
- [README](https://github.com/Azure/terraform-azurerm-diskencrypt/blob/master/README.md)
- [Issues](https://github.com/Azure/terraform-azurerm-diskencrypt/issues)
- [Releases](https://github.com/Azure/terraform-azurerm-diskencrypt/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
