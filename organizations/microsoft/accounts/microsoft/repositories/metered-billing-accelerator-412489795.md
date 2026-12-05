# microsoft/metered-billing-accelerator

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/metered-billing-accelerator](https://github.com/microsoft/metered-billing-accelerator)
- Default branch: main
- README: [Open upstream README](https://github.com/microsoft/metered-billing-accelerator/blob/main/README.md)
- README blob SHA: f7d35b109b64660df4e5706e9983c6b36caee6e7
- README bytes captured: 37966
- README truncated at capture limit: False
- Repository ID: 412489795
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:11:17+00:00

### Short excerpt (up to 300 words)

> This gives an overview In addition to the Allow the application developer

### README headings

- `README.md`: The metering-billing-accelerator
- tl;dr
- Table of contents
- Design goals
- Which challenges does it solve for?
- Tracking *included* usage and *overage* usage
- Showing the customer what's left for the current billing cycle
- Azure Metering API requirements
- Hourly aggregation
- Write-once / First write wins / No updates
- Batching
- Architecture
- Recording usage
- Aggregating usage
- Business logicss
- Submission to Marketplace API
- Data structures
- `resourceURI` and `resourceID`
- Client messages
- The `SubscriptionPurchased` event
- The `UsageReported` message
- State file (for a single partition)
- Configuration via environment variables
- Azure Marketplace API credential (to submit metering values to Azure)
- Infrastructure Credentials
- Endpoints
- Snapshot frequency
- Local dev setup
- Supported deployment models
- 'Self-managed' Managed Application

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Assembly overview

> This gives an overview

### Getting started and usage: Tracking *included* usage and *overage* usage

> In addition to the

### Architecture and design: Design goals

> Allow the application developer

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| F# | 347,039 |
| C# | 159,945 |
| Shell | 78,267 |
| Bicep | 55,996 |
| HTML | 32,111 |
| Jupyter Notebook | 13,324 |
| CSS | 7,200 |
| JavaScript | 904 |
| Dockerfile | 852 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- src/Metering.sln (capture: captured)
- src/AddMetadataToEventHubCapture/AddMetadataToEventHubCapture.csproj (capture: captured)
- src/Aggregator/Aggregator.csproj (capture: captured)
- src/AggregatorFunctionHost/AggregatorFunctionHost.csproj (capture: captured)
- src/Metering.BaseTypes/Metering.BaseTypes.fsproj (capture: captured)
- src/Metering.EventHub/Metering.EventHub.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 52
- Forks at capture: 29
- Last updated: 2026-10-28T15:03:02Z
- Last pushed: 2026-01-07T21:52:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/metered-billing-accelerator)
- [README](https://github.com/microsoft/metered-billing-accelerator/blob/main/README.md)
- [Issues](https://github.com/microsoft/metered-billing-accelerator/issues)
- [Releases](https://github.com/microsoft/metered-billing-accelerator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
