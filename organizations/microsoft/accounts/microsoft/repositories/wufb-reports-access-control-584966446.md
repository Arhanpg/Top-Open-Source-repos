# microsoft/wufb-reports-access-control

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/wufb-reports-access-control](https://github.com/microsoft/wufb-reports-access-control)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/wufb-reports-access-control/blob/main/README.md)
- README blob SHA: d76ad418f20a4adc6f3db6bde84c15fddc2e9b34
- README bytes captured: 14374
- README truncated at capture limit: False
- Repository ID: 584966446
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Ansible solution to deploy WUfB reports infrastructure for partitioning data and securing access using Azure RBAC.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:50:11+00:00

### Short excerpt (up to 300 words)

> This solution uses Ansible **Aggregated delivery optimization status

### README headings

- WUfB Reports Access Control
- Overview
- Architecture
- Permissions required for deployment
- Current limitations
- Configuration
- Required configuration
- Tenant info
- Define access scopes and associated Azure AD group (identified by objectId)
- Properties for the primary workspace to be used as input for data transformations
- All resources will be deployed to this location (e.g. westus2)
- Optional configuration
- All resources will be created under this group
- All resources will use this prefix and will be suffixed by the
- playbook with a resource type or scope.
- Storage account for function app
- Maximum number of days to sync.
- Not currently recommended to increase beyond 2 because LA overwrites TimeGenerated if > 48 hours.
- Python 3.11 has breaking changes to the `inspect`` module. Use 3.10 for now.
- Required parameters
- Optional parameters
- Installation of required tools
- Ansible
- Azure collection
- Node.js 18
- Azure CLI
- Azure Functions Core Tools
- Windows
- Mac
- Authorization

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This solution uses Ansible

### Limitations and security: Current limitations

> **Aggregated delivery optimization status

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 25,667 |
| JavaScript | 3,483 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- azure/functions/wufb-reports-scope-connector/package.json (capture: captured) — dependency clues: @azure/arm-monitor, @azure/arm-operationalinsights, @azure/functions, @azure/identity, @azure/monitor-ingestion, @azure/monitor-query, @microsoft/microsoft-graph-client, @microsoft/microsoft-graph-types, @types/node, isomorphic-fetch, typescript
- azure/tools/import-devices/package.json (capture: captured) — dependency clues: @azure/identity, @microsoft/microsoft-graph-client, @microsoft/microsoft-graph-types, @types/node, isomorphic-fetch, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 0
- Forks at capture: 4
- Last updated: 2026-06-11T16:19:12Z
- Last pushed: 2024-01-19T20:01:53Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/wufb-reports-access-control)
- [README](https://github.com/microsoft/wufb-reports-access-control/blob/main/README.md)
- [Issues](https://github.com/microsoft/wufb-reports-access-control/issues)
- [Releases](https://github.com/microsoft/wufb-reports-access-control/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
