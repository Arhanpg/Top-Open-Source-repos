# aws-samples/sample-multi-region-application-architecture

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-multi-region-application-architecture](https://github.com/aws-samples/sample-multi-region-application-architecture)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-multi-region-application-architecture/blob/main/README.md)
- README blob SHA: ed049f9d77621b0712332948c64392a3d2e671ac
- README bytes captured: 24058
- README truncated at capture limit: False
- Repository ID: 1280298159
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A production-style reference implementation for building and operating a Pilot Light disaster recovery architecture using AWS Application Recovery Controller (ARC) Region Switch.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T08:57:09+00:00

### Short excerpt (up to 300 words)

> The application is deployed **Flight Board** — live A production-style reference implementation AWS CLI v2 configured See CONTRIBUTING for information

### README headings

- Multi-Region Sample Application Architecture
- Table of Contents
- Why This Exists
- AirportHub — The Example Application
- What It Does
- Stack
- FlightAware Integration
- Architecture Overview
- Project Structure
- Resilience Patterns & Design Decisions
- Pilot Light (Active/Passive)
- RTO / RPO Targets & Tradeoffs
- Infrastructure Stacks
- DocumentDB Global Cluster
- CloudFront as the Traffic Switch
- CloudFront Origin Group vs Route 53 DNS Failover
- ARC Region Switch — Replacing the Runbook
- ARC Region Switch Walkthrough
- Failover: Activate us-east-2 (secondary region)
- Failback: Activate us-east-1
- FlightAware Child Plan
- ARC Human Approval — Important Setup Note
- Step 1: Get your current role name
- Returns: arn:aws:sts::ACCOUNT:assumed-role/ROLE_NAME/session
- Step 2: Get the full ARN with IAM path
- Returns: arn:aws:iam::ACCOUNT:role/aws-reserved/sso.amazonaws.com/ROLE_NAME
- Resilience Modeling with AWS Resilience Hub
- How It Works
- Resilience Policy
- Resource Discovery

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Architecture Overview

> The application is deployed

### Features and capabilities: What It Does

> **Flight Board** — live

### Architecture and design: Multi-Region Sample Application Architecture

> A production-style reference implementation

### Technology and requirements: Prerequisites

> AWS CLI v2 configured

### Limitations and security: Security

> See CONTRIBUTING for information

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 219,950 |
| TypeScript | 117,123 |
| Dockerfile | 1,430 |
| CSS | 1,331 |
| JavaScript | 1,238 |
| HTML | 362 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, rich
- airport-service/requirements.txt (capture: captured) — dependency clues: pymongo, python-jose
- app/Dockerfile (capture: captured)
- app/requirements.txt (capture: captured) — dependency clues: boto3, flask, gunicorn, pymongo, python-jose, requests
- crew-service/requirements.txt (capture: captured) — dependency clues: pymongo, python-jose
- flights-service/requirements.txt (capture: captured) — dependency clues: pymongo, python-jose, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 2
- Last updated: 2026-08-05T16:40:40Z
- Last pushed: 2026-10-23T21:30:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-multi-region-application-architecture)
- [README](https://github.com/aws-samples/sample-multi-region-application-architecture/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-multi-region-application-architecture/issues)
- [Releases](https://github.com/aws-samples/sample-multi-region-application-architecture/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
