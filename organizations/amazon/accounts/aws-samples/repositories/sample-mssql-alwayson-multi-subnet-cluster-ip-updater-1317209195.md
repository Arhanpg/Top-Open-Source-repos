# aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater](https://github.com/aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater/blob/main/README.md)
- README blob SHA: 321b8d91be0f9678687d418cb23015f155fcb051
- README bytes captured: 11167
- README truncated at capture limit: False
- Repository ID: 1317209195
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This is an automated PowerShell script to update Windows Failover Cluster and SQL Server AlwaysOn Availability Group IP addresses after migrating from on-premises to Amazon EC2.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:53:15+00:00

### Short excerpt (up to 300 words)

> 1. Auto-discovers all cluster **No network adapter modifications**

### README headings

- MSSQL AlwaysOn Cluster IP Update Script
- Recommended Script
- What It Does
- Key Design Decisions
- How It Works (Multi-Subnet)
- Prerequisites
- Pre-Requisite Steps
- Step 1 — Add Secondary IPs to Each Node's ENI
- Step 2 — Verify Cluster Service and Node State
- Step 3 — Enable PowerShell Remoting on All Nodes
- Step 4 — Verify Remoting Works
- Step 5 — Verify EC2 Metadata Access on All Nodes
- Step 6 — Ensure IMDSv2 Is Enabled
- Step 7 — Verify AG Resources Exist
- Execution
- Parameters
- Step 1 — Copy the Script
- Step 2 — Preview (Highly Recommended)
- Step 3 — Execute
- Exit Codes
- Step 4 — Test AG Failover
- Failover to a specific node
- Verify the correct IP came online
- Expected Output (3-Node Example)
- Before (on-prem, single subnet):
- After (AWS, multi-subnet):
- Output Files
- Troubleshooting
- Deployment Checklist
- Estimated Execution Time

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: What It Does

> 1. Auto-discovers all cluster

### Architecture and design: Key Design Decisions

> **No network adapter modifications**

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| PowerShell | 20,553 |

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
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-31T04:39:28Z
- Last pushed: 2026-07-30T11:58:21Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater)
- [README](https://github.com/aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater/issues)
- [Releases](https://github.com/aws-samples/sample-mssql-alwayson-multi-subnet-cluster-ip-updater/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
