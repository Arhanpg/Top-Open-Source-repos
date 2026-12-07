# Azure/PSRule.Rules.Azure

- Company: Microsoft
- GitHub account: [https://github.com/Azure](https://github.com/Azure)
- Mapping status: official-project-linked
- Repository: [Azure/PSRule.Rules.Azure](https://github.com/Azure/PSRule.Rules.Azure)
- Default branch: main
- README: [Open upstream README](https://github.com/Azure/PSRule.Rules.Azure/blob/main/README.md)
- README blob SHA: 6ef65a1537e64f178af49fb58f1b7d7cc9c81bce
- README bytes captured: 15653
- README truncated at capture limit: False
- Repository ID: 184154668
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Rules to validate Azure resources and infrastructure as code (IaC) using PSRule.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-07T14:18:35+00:00

### Short excerpt (up to 300 words)

> Invoke-PSRule -InputPath 'out/templates/' -Module PSRule for Azure provides

### README headings

- PSRule for Azure
- Project objectives
- Support
- Getting the modules
- Getting started
- Using with GitHub Actions
- Example: .github/workflows/analyze-arm.yaml
- STEP 1: Template validation
- Using with Azure Pipelines
- Example: .azure-pipelines/analyze-arm.yaml
- STEP 2: Template validation
- Using locally
- STEP 1: Install PSRule.Rules.Azure from the PowerShell Gallery
- STEP 2: Run analysis against exported data
- Export in-flight resource data
- STEP 1: Install PSRule.Rules.Azure from the PowerShell Gallery
- STEP 2: Authenticate to Azure, only required if not currently connected
- Confirm the current subscription context
- STEP 3: Exports a resource graph stored as JSON for analysis
- STEP 4: Run analysis against exported data
- Additional options
- Export data from two specific subscriptions
- Export information from two resource groups within the current subscription context
- Export data from all subscription contexts
- Only show failed results
- Display as summary results
- Scenarios
- Rule reference
- Baseline reference
- Language reference

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Display as summary results

> Invoke-PSRule -InputPath 'out/templates/' -Module

### Getting started and usage: Getting started

> PSRule for Azure provides

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PowerShell | 1,622,893 |
| C# | 1,467,609 |
| Bicep | 106,571 |
| HTML | 17,438 |
| Python | 4,608 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- PSRule.Rules.Azure.sln (capture: captured)
- packages/bicep-syntax/pyproject.toml (capture: captured) — dependency clues: pygments
- src/PSRule.Rules.Azure.Benchmark/PSRule.Rules.Azure.Benchmark.csproj (capture: captured)
- src/PSRule.Rules.Azure.BuildTool/PSRule.Rules.Azure.BuildTool.csproj (capture: captured)
- src/PSRule.Rules.Azure.Patterns/PSRule.Rules.Azure.Patterns.csproj (capture: captured)
- src/PSRule.Rules.Azure.Tool/PSRule.Rules.Azure.Tool.csproj (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 449
- Forks at capture: 114
- Last updated: 2026-11-24T23:05:24Z
- Last pushed: 2026-12-04T15:22:42Z
- Topics: azure, azure-templates, cicd, devops, devops-tools, hacktoberfest, infrastructure-as-code, powershell, powershell-module, ps-rule, rule, testing-tools

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/Azure/PSRule.Rules.Azure)
- [README](https://github.com/Azure/PSRule.Rules.Azure/blob/main/README.md)
- [Issues](https://github.com/Azure/PSRule.Rules.Azure/issues)
- [Releases](https://github.com/Azure/PSRule.Rules.Azure/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
