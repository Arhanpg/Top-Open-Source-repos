# aws-samples/sample-odb-launch-using-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-odb-launch-using-terraform](https://github.com/aws-samples/sample-odb-launch-using-terraform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-odb-launch-using-terraform/blob/main/README.md)
- README blob SHA: 775feccd31ddd60ffa4262bca77078d107dbbe04
- README bytes captured: 20688
- README truncated at capture limit: False
- Repository ID: 1144480643
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:33:49+00:00

### Short excerpt (up to 300 words)

> Oracle Database@AWS delivers Oracle ┌──────────────────────────────────────────────────────────────┐ │ AWS VPC **Terraform** >= 1.6.0 **AWS

### README headings

- Oracle Database@AWS — Terraform Infrastructure as Code
- Overview
- Repository Structure
- Deployment Scenarios
- Architecture
- Prerequisites
- Supported Regions
- Quick Start
- Scenario 1 — Full Deployment
- Scenario 2 — Existing Exadata
- Edit terraform.tfvars — set existing_exadata_infra_id to your Exadata ID
- Scenario 3 — Network + Peering Only
- Deploy in a Different Region
- Post-Apply: Add ODB Peering Routes (Required)
- Get outputs from Terraform
- Add route to each private route table
- Modules
- `modules/networking`
- `modules/odb`
- ODB Network Deletion and OCI Cleanup
- Known Terraform Provider Gaps
- `aws_route` does not support `odb_network_arn` target
- `aws_odb_cloud_vm_cluster` documentation: `db_servers` parameter
- `aws_odb_network_peering_connection` missing Peer Network CIDRs and Peer Network Route Table ID
- `aws_odb_cloud_vm_cluster` missing `system_version` argument
- VM Cluster behavioral notes
- Key Design Decisions
- IP Address Planning
- Outputs
- Original Sample Code

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> Oracle Database@AWS delivers Oracle

### Architecture and design: Architecture

> ┌──────────────────────────────────────────────────────────────┐ │ AWS VPC

### Technology and requirements: Prerequisites

> **Terraform** >= 1.6.0 **AWS

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 70,027 |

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
- Forks at capture: 1
- Last updated: 2026-05-19T19:00:23Z
- Last pushed: 2026-05-19T19:00:14Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-odb-launch-using-terraform)
- [README](https://github.com/aws-samples/sample-odb-launch-using-terraform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-odb-launch-using-terraform/issues)
- [Releases](https://github.com/aws-samples/sample-odb-launch-using-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
