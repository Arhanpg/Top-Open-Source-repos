# Azure/terraform-provider-aca

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/terraform-provider-aca](https://github.com/Azure/terraform-provider-aca)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/terraform-provider-aca/blob/main/README.md)
- README blob SHA: aa4d6c66ff322d093149b2679020e76c448ae979
- README bytes captured: 10990
- README truncated at capture limit: False
- Repository ID: 1178290129
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

The official Azure Container Apps Terraform module.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:53:53+00:00

### Short excerpt (up to 300 words)

> module "aca" { source module "aca" { source graph TD Root["Root Module"]

### README headings

- Terraform Extension Layer for Azure Container Apps
- The Problem
- Key Features
- Quick Start
- With Networking + Observability
- With Preview Features (AzAPI overlay)
- Examples
- Architecture
- Submodules
- Native Sandbox Data-Plane Provider
- Migration Guide
- Capability Registry
- Testing
- Automated API Coverage
- Requirements
- License
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: With Preview Features (AzAPI overlay)

> module "aca" { source

### Getting started and usage: Quick Start

> module "aca" { source

### Architecture and design: Architecture

> graph TD Root["Root Module"]

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 176,280 |
| HCL | 151,726 |
| PowerShell | 34,494 |
| Shell | 2,715 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- provider/go.mod (capture: captured) — dependency clues: github.com/Azure/azure-sdk-for-go/sdk/azcore, github.com/Azure/azure-sdk-for-go/sdk/azidentity, github.com/Azure/azure-sdk-for-go/sdk/internal, github.com/AzureAD/microsoft-authentication-library-for-go, github.com/fatih/color, github.com/golang-jwt/jwt/v5, github.com/golang/protobuf, github.com/google/uuid, github.com/hashicorp/go-hclog, github.com/hashicorp/go-plugin, github.com/hashicorp/go-uuid, github.com/hashicorp/terraform-plugin-framework, github.com/hashicorp/terraform-plugin-framework-timeouts, github.com/hashicorp/terraform-plugin-framework-validators, github.com/hashicorp/terraform-plugin-go, github.com/hashicorp/terraform-plugin-log, github.com/hashicorp/terraform-registry-address, github.com/hashicorp/terraform-svchost, github.com/hashicorp/yamux, github.com/kylelemons/godebug
- examples/sandbox_code_interpreter/src/Dockerfile (capture: captured)
- examples/sandbox_code_interpreter/src/requirements.txt (capture: captured) — dependency clues: beautifulsoup4, lxml, mcp, pandas, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 1
- Forks at capture: 4
- Last updated: 2026-09-24T06:42:30Z
- Last pushed: 2026-12-02T17:20:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/terraform-provider-aca)
- [README](https://github.com/Azure/terraform-provider-aca/blob/main/README.md)
- [Issues](https://github.com/Azure/terraform-provider-aca/issues)
- [Releases](https://github.com/Azure/terraform-provider-aca/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
