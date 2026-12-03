# microsoft/fluent-bit-azure-log-analytics

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/fluent-bit-azure-log-analytics](https://github.com/microsoft/fluent-bit-azure-log-analytics)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/fluent-bit-azure-log-analytics/blob/main/README.md)
- README blob SHA: 9877f0967753929503bbc88cf3bff5636a9c8295
- README bytes captured: 6256
- README truncated at capture limit: False
- Repository ID: 338934300
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

End-to-end walk through on using Fluent Bit on Kubernetes to log to Azure Log Analytics

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:22:02+00:00

### Short excerpt (up to 300 words)

> Knowledge of Azure, Kubernetes,

### README headings

- Fluent Bit - Azure Log Analytics
- Prerequisites
- Clone this repo
- Create Kubernetes Dependencies
- create namespace, service account, cluster role, cluster role binding
- Create Azure Log Analytics Workspace
- Select Azure Subscription
- login to Azure (if necessary)
- get list of subscriptions
- select subscription (if necesary)
- Create Log Analytics Workspace
- add az cli extension
- this extension is in preview
- set environment variables (edit if desired)
- this value must be unique
- create resource group
- create Log Analytics Workspace
- check for workspace name is not unique error
- export LogAppName with a different name and try again
- delete secrets (if exist)
- you can safely ignore a not found error
- add Log Analytics secrets
- verify the secrets are set properly (base 64 encoded)
- Deploy to Kubernetes
- Update Config (if required)
- apply the fluentbit config
- start fluentbit daemonset
- check daemonset until fluent-bit is running
- check fluent-bit logs
- run log app - this will generate 5 log entries

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites

> Knowledge of Azure, Kubernetes,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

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
- Stars at capture: 22
- Forks at capture: 9
- Last updated: 2026-10-03T21:26:41Z
- Last pushed: 2021-07-08T07:18:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/fluent-bit-azure-log-analytics)
- [README](https://github.com/microsoft/fluent-bit-azure-log-analytics/blob/main/README.md)
- [Issues](https://github.com/microsoft/fluent-bit-azure-log-analytics/issues)
- [Releases](https://github.com/microsoft/fluent-bit-azure-log-analytics/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
