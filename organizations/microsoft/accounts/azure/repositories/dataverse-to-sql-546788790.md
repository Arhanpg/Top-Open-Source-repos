# Azure/dataverse-to-sql

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/dataverse-to-sql](https://github.com/Azure/dataverse-to-sql)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/dataverse-to-sql/blob/main/README.md)
- README blob SHA: d29cdc635e93646c7840445900a1bd393899f0a7
- README bytes captured: 35087
- README truncated at capture limit: False
- Repository ID: 546788790
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Repository of the DataverseToSql tool for the incremental copy of data between Synapse Link for Dataverse and Azure SQL Database

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-28T18:14:20+00:00

### Short excerpt (up to 300 words)

> The Spark notebooks require The core functionality of A source Dataverse environment.

### README headings

- DataverseToSql
- Alternatives
- Why?
- How it works
- Definitions
- Prerequisites
- Setup
- Azure Region
- Azure storage account
- Assign the Storage Blob Data Contributor role to the dv2sql user
- Assign storage permissions to the dv2sql user
- Configure the storage firewall to allow network access from all networks
- Storage containers
- Azure Synapse Analytics workspace
- Azure Synapse Apache Spark pool
- Install required packages
- Assign storage permissions to the Synapse workspace
- Synapse Link for Dataverse
- Azure SQL Database
- Configure Azure SQL for Azure AD authentication
- Configure the Azure SQL firewall
- Assign db_owner role to the dv2sql user inside the Azure SQL Database
- Assign db_owner role to the Synapse Workspace identity inside the Azure SQL Database
- Azure Function App
- Azure Function App managed identity
- Assign storage permissions to the Azure Function App managed identity
- Assign db_owner role to the Azure Function App managed identity inside the Azure SQL Database
- Assign Synapse Administrator permissions to the Azure Function App managed identity
- Configure the Azure Function App settings
- Install the required software on the local environment

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install required packages

> The Spark notebooks require

### Architecture and design: How it works

> The core functionality of

### Technology and requirements: Prerequisites

> A source Dataverse environment.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 186,847 |
| Jupyter Notebook | 23,825 |
| TSQL | 9,037 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/DataverseToSql/DataverseToSql.sln (capture: captured)
- src/DataverseToSql/AzureStorageFileProvider/AzureStorageFileProvider.csproj (capture: captured)
- src/DataverseToSql/BlockBlobClientRangeCopyExtension/BlockBlobClientRangeCopyExtension.csproj (capture: captured)
- src/DataverseToSql/DataverseToSql.Cli/DataverseToSql.Cli.csproj (capture: captured)
- src/DataverseToSql/DataverseToSql.Core/DataverseToSql.Core.csproj (capture: captured)
- src/DataverseToSql/DataverseToSql.Function/DataverseToSql.Function.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 31
- Forks at capture: 13
- Last updated: 2026-06-15T09:36:08Z
- Last pushed: 2024-06-11T20:18:18Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/dataverse-to-sql)
- [README](https://github.com/Azure/dataverse-to-sql/blob/main/README.md)
- [Issues](https://github.com/Azure/dataverse-to-sql/issues)
- [Releases](https://github.com/Azure/dataverse-to-sql/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
