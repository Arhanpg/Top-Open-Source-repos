# microsoft/mcsa-observability

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/mcsa-observability](https://github.com/microsoft/mcsa-observability)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/mcsa-observability/blob/main/README.md)
- README blob SHA: f77def84e45e16ad0d8f93922aee191bcd0ee873
- README bytes captured: 17087
- README truncated at capture limit: False
- Repository ID: 751588528
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

MCSA-Observability

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:50:01+00:00

### Short excerpt (up to 300 words)

> The following section describes The following diagram gives

### README headings

- Observability at Scale
- Features
- Multi-tenant monitoring
- Configurable near real time data pull
- Deep linking to Azure Portal
- Architecture
- Components
- Azure Monitor
- Recommended SKU
- Availability Metrics
- Visualization
- Getting Started
- Prerequisites
- Environment
- Install using Terraform
- Clone git repo into the folder
- Please setup the following required parameters for the script to run:
- prefix - prefix string to identify the resources created with this deployment. eg: test
- subscriptionId - subscriptionId where the solution will be deployed to
- location - location where the azure resources will be created. eg: eastus
- change directory to where the repo is cloned
- set current working directory
- install pre-requisites
- change directory to where Terraform main.tf is located
- 1. Create resources using Terraform
- run a plan on the root file
- run apply on the root file
- add "grafana admin" role to the user as described here - https://learn.microsoft.com/en-us/azure/managed-grafana/how-to-share-grafana-workspace?tabs=azure-portal
- run post installation script to set up some additional variables
- create api key and export all variables

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Getting Started

> The following section describes

### Architecture and design: Architecture

> The following diagram gives

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 42,935 |
| C# | 35,727 |
| Shell | 11,042 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Observability.sln (capture: captured)
- AdxIngestFunctionApp/AdxIngestFunctionApp.csproj (capture: captured)
- SchedulePipelineFunctionApp/SchedulePipelineFunctionApp.csproj (capture: captured)
- Utils/Utils.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 9
- Forks at capture: 3
- Last updated: 2026-10-01T17:23:49Z
- Last pushed: 2024-08-23T00:44:30Z
- Topics: azure, grafana, monitoring

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/mcsa-observability)
- [README](https://github.com/microsoft/mcsa-observability/blob/main/README.md)
- [Issues](https://github.com/microsoft/mcsa-observability/issues)
- [Releases](https://github.com/microsoft/mcsa-observability/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
