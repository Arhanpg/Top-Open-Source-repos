# aws-samples/sample-ip-assessment-tool

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ip-assessment-tool](https://github.com/aws-samples/sample-ip-assessment-tool)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ip-assessment-tool/blob/main/README.md)
- README blob SHA: 4727e675ee27f40035241df4566f173fefd51243
- README bytes captured: 12914
- README truncated at capture limit: False
- Repository ID: 1192223434
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CLI tool that scans an entire AWS Organization to produce a consolidated inventory of active IP addresses, Elastic IPs across all member accounts and regions. Designed to support IPAM Advanced Tier adoption decisions.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:06:27+00:00

### Short excerpt (up to 300 words)

> account_id, account_name, region, active_ips, git clone git@github.com:aws-samples/sample-ip-assessment-tool.git pip install -r requirements.txt **Regions:** Every run scans

### README headings

- IP Assessment Tool
- Quick Start
- Navigate to the code directory, Create and activate a virtual environment
- Install dependencies
- Run the assessment across the whole AWS Organization
- Scan ONLY the account for your current credentials (no Organizations access or
- cross-account role needed — e.g. when running from the management account)
- Parse an existing report
- CLI Options
- Common usage
- Whole AWS Organization, all enabled regions (default)
- A single account via Organizations discovery (assumes the role into it)
- Several specific accounts
- Only the account of your current credentials — no Organizations access or
- cross-account role needed (e.g. running from the management account)
- Use a non-default cross-account role name
- Re-read a previously generated JSON report (no AWS calls)
- Scope and limitations
- Prerequisites
- AWS Configuration
- Configure SSO
- Run the tool with a specific profile
- Required IAM Permissions
- What It Collects
- IPv4 vs IPv6 Billing Methodology
- Report Output
- Summary CSV columns
- ENI Detail CSV columns
- EIP Detail CSV columns
- Service Detection

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary CSV columns

> account_id, account_name, region, active_ips,

### Getting started and usage: Quick Start

> git clone git@github.com:aws-samples/sample-ip-assessment-tool.git

### Technology and requirements: Install dependencies

> pip install -r requirements.txt

### Limitations and security: Scope and limitations

> **Regions:** Every run scans

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 74,980 |
| HTML | 11 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pydantic, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-21T18:25:24Z
- Last pushed: 2026-10-16T18:48:52Z
- Topics: active-ip, elastic-ips, ipam

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ip-assessment-tool)
- [README](https://github.com/aws-samples/sample-ip-assessment-tool/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ip-assessment-tool/issues)
- [Releases](https://github.com/aws-samples/sample-ip-assessment-tool/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
