# aws-samples/sample-SecurityHub-Automation-Rule-Migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-SecurityHub-Automation-Rule-Migration](https://github.com/aws-samples/sample-SecurityHub-Automation-Rule-Migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-SecurityHub-Automation-Rule-Migration/blob/main/README.md)
- README blob SHA: 97821c8a565de95b08aeab184bed5351bffe2e00
- README bytes captured: 6610
- README truncated at capture limit: False
- Repository ID: 1107195271
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T12:12:24+00:00

### Short excerpt (up to 300 words)

> The migration orchestrator calls pip install --upgrade boto3 **AWS CLI**: Latest version Migrate AWS Security Hub

### README headings

- Security Hub CSPM to OCSF Migration Tool
- Prerequisites
- Update AWS CLI
- Install Python dependencies
- Quick Start
- Basic migration (rules created in DISABLED state for safety)
- Replace region placeholders with actual regions such as us-east-1, us-east-2, etc.
- Create rules in ENABLED state (skip manual validation step)
- Recommended approach is to create in disabled state, review migrated rules, and then update to enabled, but this option allows you create all new rules in enabled state
- Replace region placeholders with actual regions such as us-east-1, us-east-2, etc. where you like to discover existing Securit Hub CSPM automation rules
- What It Does
- Deployment Strategies
- Output Files
- Deploy Rules
- Deploy Command
- Navigate to the output directory (default: ./migration-output)
- Deploy the CloudFormation template, update region and stack name if needed
- Repeat for each region if using Region-by-Region deployment, each template will have region added to name
- Rule Status Options
- Enable Rules After Validation
- Update region as needed
- Update stack-name and region as needed

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> The migration orchestrator calls

### Getting started and usage: Install Python dependencies

> pip install --upgrade boto3

### Technology and requirements: Prerequisites

> **AWS CLI**: Latest version

### Limitations and security: Security Hub CSPM to OCSF Migration Tool

> Migrate AWS Security Hub

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 182,580 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2025-11-30T19:27:12Z
- Last pushed: 2025-11-30T19:25:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-SecurityHub-Automation-Rule-Migration)
- [README](https://github.com/aws-samples/sample-SecurityHub-Automation-Rule-Migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-SecurityHub-Automation-Rule-Migration/issues)
- [Releases](https://github.com/aws-samples/sample-SecurityHub-Automation-Rule-Migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
