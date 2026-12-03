# aws-samples/aws-organizations-tool

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-organizations-tool](https://github.com/aws-samples/aws-organizations-tool)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-organizations-tool/blob/main/README.md)
- README blob SHA: 0ff4d58682816a91558e7ec97f23539c637d7b8b
- README bytes captured: 24526
- README truncated at capture limit: False
- Repository ID: 607254662
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:13:50+00:00

### Short excerpt (up to 300 words)

> The documentation is made Ensure state of AWS **orgtool** is a configuration

### README headings

- Getting started with AWS Organizations Tool
- Features
- Installation
- Editable copy using virtual environment (recommended):
- Editable copy
- Uninstall:
- Configuration quick start
- Console Scripts
- IaC setup into an existing master account of an existing AWS Organization
- Step1: Get information from your master account and how your AWS Organization is configured
- Step2: Run the setup:
- Step3: You can look at your AWS Master account to look at the changes:
- Step4: Make a change into your organization using Infrastructure as Code:
- Organizational Unit Specification.
- This specification maps the Organization's structure and assigns policies and
- accounts to organizational units.
- Each organizational_unit spec (OU) has the following attributes:
- Name (str):     The name of the OU (required)
- Ensure (str):   One of 'present' (default) or 'absent'.  Setting to
- 'absent' will cause the OU to be deleted but
- only if no accounts are still assigned to the OU.
- Accounts (list(str)):
- List of account names assigned to this OU.
- SC_Policies (list(str)):
- List of Service Control Policies attached to this OU.
- Child_OU (list(organizational_unit)):
- List of child Organizational Units (recursive structure).
- IncludeConfigPath (string):
- Path to the config file of an orgtool configuration to include here for the tree and merge for the Accounts and SCPs
- The Name of OU is equal to the name of the upper OU in the included configuration

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: License Summary

> The documentation is made

### Features and capabilities: Features

> Ensure state of AWS

### Getting started and usage: Getting started with AWS Organizations Tool

> **orgtool** is a configuration

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 256,878 |
| Shell | 11,180 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 18
- Forks at capture: 3
- Last updated: 2025-09-08T15:03:50Z
- Last pushed: 2025-09-08T15:03:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-organizations-tool)
- [README](https://github.com/aws-samples/aws-organizations-tool/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-organizations-tool/issues)
- [Releases](https://github.com/aws-samples/aws-organizations-tool/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
