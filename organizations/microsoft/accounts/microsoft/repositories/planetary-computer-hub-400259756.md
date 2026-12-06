# microsoft/planetary-computer-hub

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/planetary-computer-hub](https://github.com/microsoft/planetary-computer-hub)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/planetary-computer-hub/blob/main/README.md)
- README blob SHA: 519456cf17a5ff259d026d11aebcd7c1fba93678
- README bytes captured: 17804
- README truncated at capture limit: False
- Repository ID: 400259756
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Configuration for https://planetarycomputer.microsoft.com/compute

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T23:58:05+00:00

### Short excerpt (up to 300 words)

> See the [user documentation][hub]

### README headings

- Planetary Computer Hub
- Overview
- Helm
- Terraform
- acr.tf
- aks.tf
- hub.tf
- keyvault.tf
- logs.tf
- outputs.tf
- providers.tf
- rg.tf
- variables.tf
- vnet.tf
- data-volumes.tf
- Manual Resources
- Keyvault secrets reference
- Continuous deployment
- AKS RBAC
- Velero backup configuration
- Opencensus monitor service
- API Management integration
- Testing
- ACR Integration
- Custom UI
- Ingress
- Derived variables
- az keyvault network-rule add --subnet (az network vnet subnet show -n $SUBNET_NAME -g $RESOURCE_GROUP --vnet-name $VNET_NAME --query id -o tsv) -n $KEYVAULT_NAME
- Additional References
- Contributing

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> See the [user documentation][hub]

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 34,420 |
| HTML | 19,762 |
| Shell | 9,775 |
| Python | 8,443 |
| Makefile | 183 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- dependencies/package.json (capture: captured) — dependency clues: dask-labextension
- dependencies/requirements.txt (capture: captured) — dependency clues: dask-gateway, dask-labextension, jupyterhub, jupyterlab
- dockerfiles/Makefile (capture: captured)
- helm/chart/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 46
- Forks at capture: 12
- Last updated: 2026-06-15T08:26:05Z
- Last pushed: 2024-05-25T23:19:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/planetary-computer-hub)
- [README](https://github.com/microsoft/planetary-computer-hub/blob/main/README.md)
- [Issues](https://github.com/microsoft/planetary-computer-hub/issues)
- [Releases](https://github.com/microsoft/planetary-computer-hub/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
