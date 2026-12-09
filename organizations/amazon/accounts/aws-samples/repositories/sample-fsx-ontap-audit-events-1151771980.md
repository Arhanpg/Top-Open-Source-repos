# aws-samples/sample-fsx-ontap-audit-events

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-fsx-ontap-audit-events](https://github.com/aws-samples/sample-fsx-ontap-audit-events)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-fsx-ontap-audit-events/blob/main/README.md)
- README blob SHA: fd33cb57d9bf0cede1d794235307acd25b41a4db
- README bytes captured: 17401
- README truncated at capture limit: False
- Repository ID: 1151771980
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T15:36:51+00:00

### Short excerpt (up to 300 words)

> This project implements an **Additional S3 Access Points** **EventBridge (Schedule)**: Triggers audit **Node.js 14.x+** - Required volume create -volume ntfs

### README headings

- FSx ONTAP Audit Event Processing
- Overview
- Architecture
- Components
- Project Structure
- Requirements
- AWS Resources
- Software Prerequisites
- Optional (for Examples)
- Quick Start
- 1. Install Tools
- 2. Setup Project
- 3. Deploy
- Optional: Event Routing Configuration
- Create routing config file
- Deploy with routing
- ONTAP Audit Configuration
- Basic Audit Configuration
- Create a volume to store audit logs
- Create audit configuration with 1-minute rotation
- Enable audit logging
- Verify configuration
- NTFS Access Auditing (SMB)
- 1. Create a volume with NTFS security style
- 2. Create a share for the volume
- 3. Create an NTFS security descriptor (requires advanced privileges)
- 4. Add NTFS SACL access control entries for success and failure
- 5. Create an audit policy
- 6. Add a task to the security policy
- 7. Apply the security policy

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This project implements an

### Getting started and usage: Optional (for Examples)

> **Additional S3 Access Points**

### Architecture and design: Components

> **EventBridge (Schedule)**: Triggers audit

### Technology and requirements: Software Prerequisites

> **Node.js 14.x+** - Required

### Limitations and security: 1. Create a volume with NTFS security style

> volume create -volume ntfs

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,408,963 |
| Shell | 3,807 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs
- lambda/audit_processor/requirements.txt (capture: captured) — dependency clues: boto3, defusedxml, python-evtx
- lambda/file_processor/requirements.txt (capture: captured) — dependency clues: Pillow, boto3
- layers/evtx/requirements.txt (capture: captured) — dependency clues: python-evtx
- layers/pillow/requirements.txt (capture: captured) — dependency clues: Pillow

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-04-13T05:49:08Z
- Last pushed: 2026-03-02T21:47:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-fsx-ontap-audit-events)
- [README](https://github.com/aws-samples/sample-fsx-ontap-audit-events/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-fsx-ontap-audit-events/issues)
- [Releases](https://github.com/aws-samples/sample-fsx-ontap-audit-events/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
