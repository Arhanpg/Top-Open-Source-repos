# microsoft/Intune-PowerShell-SDK

- Company: Microsoft
- GitHub account: [https://github.com/microsoft](https://github.com/microsoft)
- Mapping status: verified
- Repository: [microsoft/Intune-PowerShell-SDK](https://github.com/microsoft/Intune-PowerShell-SDK)
- Default branch: master
- README: [Open upstream README](https://github.com/microsoft/Intune-PowerShell-SDK/blob/master/README.md)
- README blob SHA: fe765ea1c15fc59f616b6d790067c26713ed0f0a
- README bytes captured: 9492
- README truncated at capture limit: False
- Repository ID: 137129217
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Native PowerShell support for invoking Microsoft Intune Graph API to enable IT Pro scenario automation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:31:58+00:00

### Short excerpt (up to 300 words)

> Standard PowerShell objects are Importing the MSOnline cmdlets

### README headings

- Table of Contents
- Intune-PowerShell-SDK
- Getting started
- One-time setup (PowerShell Gallery)
- One-time setup (GitHub)
- Before this module is used in your organization
- Each time you use the module
- 1. Create the PSCredential object
- 2. Log in with these credentials
- 1. Setup the environment
- For example, in a National Cloud environment, the following is required before logging in
- 2. Log in
- 3. Use the cmdlets
- NOTE: If the schema version has been changed to something other than "v1.0" as in the above
- "Update-MSGraphEnvironment" command, only "Invoke-MSGraphRequest" should be used to make calls,
- because the standard cmdlets (e.g. "Get-IntuneMobileApp") have been generated based on the
- "v1.0" schema, and can produce unexpected results when used with other schema versions
- Discovering available commands
- Example usage
- Retrieving objects
- The filter string follows the same rules as specified in the OData v4.0 specification.
- Filter string construction rules: http://docs.oasis-open.org/odata/odata/v4.0/errata03/os/complete/abnf/odata-abnf-construction-rules.txt
- Creating objects
- Modifying objects
- Deleting objects
- Calling functions and actions
- Get a device to lock
- Lock this device
- Tips and Tricks
- Notable features

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Notable features

> Standard PowerShell objects are

### Limitations and security: Known issues and workarounds

> Importing the MSOnline cmdlets

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| C# | 13,124,660 |
| PowerShell | 12,384 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- PowerShellGraphSDK.csproj (capture: captured)
- PowerShellGraphSDK.sln (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 377
- Forks at capture: 84
- Last updated: 2026-11-19T20:59:07Z
- Last pushed: 2023-07-17T00:24:56Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/microsoft/Intune-PowerShell-SDK)
- [README](https://github.com/microsoft/Intune-PowerShell-SDK/blob/master/README.md)
- [Issues](https://github.com/microsoft/Intune-PowerShell-SDK/issues)
- [Releases](https://github.com/microsoft/Intune-PowerShell-SDK/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
