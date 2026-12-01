# microsoft/EntraExporter

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/EntraExporter](https://github.com/microsoft/EntraExporter)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/EntraExporter/blob/main/README.md)
- README blob SHA: 78fecd637eeaed40182daa7f23a286e5399bc6fb
- README bytes captured: 9644
- README truncated at capture limit: False
- Repository ID: 350141611
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

PowerShell module to export a local copy of an Entra (Azure AD) tenant configuration.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T21:09:06+00:00

### Short excerpt (up to 300 words)

> Install-Module EntraExporter

### README headings

- Entra Exporter
- Installing the module
- Using the module
- Connecting and exporting your config
- if "PIMResources" export is selected, you need to be granted RBAC role "Management Group Reader" at the "Tenant Root Group" level (to be able to read Management Groups)
- if  "IAM" export is selected, you need to be granted RBAC role "Reader" at the "Tenant Root Group" level (to be able to read all subscriptions and their resources)
- Export options
- export default all users as well as default objects and settings
- export applications only
- export B2C specific properties only
- export B2B properties along with AD properties
- Exported configuration includes
- Integrate to Azure DevOps Pipeline
- FAQs
- Error 'Could not find a part of the path' when exported JSON file paths are longer than 260 characters
- Trademarks

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installing the module

> Install-Module EntraExporter

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PowerShell | 317,737 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 890
- Forks at capture: 134
- Last updated: 2026-11-26T03:53:04Z
- Last pushed: 2025-11-16T04:46:40Z
- Topics: azuread, backup, entra, export

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/EntraExporter)
- [README](https://github.com/microsoft/EntraExporter/blob/main/README.md)
- [Issues](https://github.com/microsoft/EntraExporter/issues)
- [Releases](https://github.com/microsoft/EntraExporter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
