# aws-samples/sample-healthdataaccelerator-demo

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-healthdataaccelerator-demo](https://github.com/aws-samples/sample-healthdataaccelerator-demo)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-healthdataaccelerator-demo/blob/main/README.md)
- README blob SHA: d880be862465b569da595c8129b0fd222bea0ab3
- README bytes captured: 20436
- README truncated at capture limit: False
- Repository ID: 1355057772
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:25:15+00:00

### Short excerpt (up to 300 words)

> This workshop deploys a pip install -r requirements.txt A hands-on workshop demonstrating AWS Account with appropriate All data encrypted at

### README headings

- AWS Healthcare Data Architecture Workshop
- Overview
- Architecture
- The HealthLake Value Proposition
- Components
- HealthLake Sync Architecture
- Repository Structure — Submodule Architecture
- Upstream Submodule Code (do not modify)
- hdademo Customizations (project-specific code)
- Accelerator Submodule Integration
- Prerequisites
- Quick Start
- 1. Clone the Repository
- 2. Setup Environment
- Create virtual environment
- Install dependencies
- Build the Patient Dashboard
- 3. Bootstrap CDK (first time only)
- 4. Configure Access
- 5. Deploy OpenEMR Stack
- 6. Load Sample Data (Optional)
- Scripts are numbered 01-21 and create realistic patient data
- Additional Stacks
- Full Demo (All Components)
- Orchestrated deployment (recommended): `scripts/deploy.sh`
- Self-signed / domain-less variant (default)
- DNS variant (Route53 domain + DNS-validated ACM certs)
- Self-signed / domain-less
- DNS (pass the SAME context the stacks were deployed with)
- TLS variants

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This workshop deploys a

### Getting started and usage: Install dependencies

> pip install -r requirements.txt

### Architecture and design: AWS Healthcare Data Architecture Workshop

> A hands-on workshop demonstrating

### Technology and requirements: Prerequisites

> AWS Account with appropriate

### Limitations and security: Security Notes

> All data encrypted at

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 557,043 |
| JavaScript | 49,621 |
| Shell | 22,218 |
| CSS | 10,053 |
| HTML | 463 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, aws-cdk.aws-lambda-python-alpha, boto3, cdk-nag, constructs, requests
- patient-dashboard/package.json (capture: captured) — dependency clues: @vitejs/plugin-react, react, react-dom, react-router-dom, vite
- lambda/data_loader/requirements.txt (capture: captured) — dependency clues: boto3, mysql-connector-python, numpy, pydicom, requests
- lambda/openemr_db_sync/requirements.txt (capture: captured) — dependency clues: boto3, pymysql, requests
- lambda/openemr_healthlake_sync/requirements.txt (capture: captured) — dependency clues: boto3, pymysql, requests
- lambda/openemr_oauth_provisioner/requirements.txt (capture: captured) — dependency clues: boto3, pymysql, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-10-21T18:25:26Z
- Last pushed: 2026-12-01T09:43:36Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-healthdataaccelerator-demo)
- [README](https://github.com/aws-samples/sample-healthdataaccelerator-demo/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-healthdataaccelerator-demo/issues)
- [Releases](https://github.com/aws-samples/sample-healthdataaccelerator-demo/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
