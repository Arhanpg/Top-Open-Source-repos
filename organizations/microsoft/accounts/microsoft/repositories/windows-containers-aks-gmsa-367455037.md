# microsoft/Windows-Containers-AKS-gMSA

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Windows-Containers-AKS-gMSA](https://github.com/microsoft/Windows-Containers-AKS-gMSA)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/Windows-Containers-AKS-gMSA/blob/main/README.md)
- README blob SHA: 46ca59a641b2daede0c95735cb0c231ffa4bc0c1
- README bytes captured: 11593
- README truncated at capture limit: False
- Repository ID: 367455037
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

gMSA tooling for configuring Windows containers on AKS for Active Directory dependent applications.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:54:01+00:00

### Short excerpt (up to 300 words)

> Confirm-AksGMSAConfiguration -AksResourceGroupName $params["aks-cluster-rg-name"] -AksClusterName Import the PowerShell module:

### README headings

- AKS gMSA PowerShell Tool
- Requirements
- Environment
- Tooling
- Usage
- Setup AKS with gMSA
- Confirm that the AKS cluster has gMSA feature properly configured
- Setup standard domain user and gMSA
- Create the standard domain user
- Creates the standard domain user.
- Create the gMSA
- Creates the gMSA account, and it authorizes only the standard domain user.
- Setup AKV (Azure Key Vault) and Azure user-assigned MI (Managed Identity)
- Create the Azure key vault
- The Azure key vault will have a secret with the credentials of the standard
- domain user authorized to fetch the gMSA.
- Create the Azure user-assigned managed identity
- Grant AKV access to the AKS Windows hosts
- Appends the user-assigned managed identity to the AKS Windows agent pools given as input parameter.
- Configures the AKV read access policy for the user-assigned managed identity.
- Setup gMSA credential spec with the RBAC resources
- Creates the gMSA credential spec.
- Configures the appropriate RBAC resources (ClusterRole and RoleBinding) for the spec.
- Executes AD commands to get the appropriate domain information for the credential spec.
- Validation
- Collect Logs
- Extracts the following logs from each Windows host:
- - kubelet logs.
- - CCG (Container Credential Guard) logs (as a .evtx file).
- Setup sample application using gMSA

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Confirm that the AKS cluster has gMSA feature properly configured

> Confirm-AksGMSAConfiguration -AksResourceGroupName $params["aks-cluster-rg-name"] -AksClusterName

### Getting started and usage: Usage

> Import the PowerShell module:

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PowerShell | 121,558 |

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
- Stars at capture: 4
- Forks at capture: 3
- Last updated: 2026-10-03T21:42:22Z
- Last pushed: 2026-02-24T22:57:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Windows-Containers-AKS-gMSA)
- [README](https://github.com/microsoft/Windows-Containers-AKS-gMSA/blob/main/README.md)
- [Issues](https://github.com/microsoft/Windows-Containers-AKS-gMSA/issues)
- [Releases](https://github.com/microsoft/Windows-Containers-AKS-gMSA/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
