# aws-samples/sample-ManagedAutoScaler

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ManagedAutoScaler](https://github.com/aws-samples/sample-ManagedAutoScaler)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ManagedAutoScaler/blob/main/README.md)
- README blob SHA: c593422e7b56459497a9606ce5cc542231b7e826
- README bytes captured: 17854
- README truncated at capture limit: False
- Repository ID: 1033240352
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Custom Amazon Aurora Auto Scaling solution using AWS Lambda and EventBridge that extends native Aurora auto-scaling capabilities. Automatically provisions reader instances across multiple AZs and instance types during capacity constraints, with intelligent scale-down based on CPU utilization.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T18:07:15+00:00

### Short excerpt (up to 300 words)

> This automated scaling solution **Intelligent Scale-Up**: Triggered by ┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐ │ AWS CLI configured with **Minimum Size Requirements**: Define

### README headings

- Aurora PostgreSQL Auto-Scaling System Overview
- Why This Solution?
- 🚀 Features
- 🔍 Architecture Diagram
- 💡 Solution Value
- 📁 Project Structure
- ⚙️ Configuration
- Core Variables
- Database Engine Configuration
- Instance Configuration
- Notification Settings
- Security Hardening
- Fallback Strategies
- 🛠️ Deployment
- Prerequisites
- Required AWS Permissions
- Step-by-Step Deployment
- Example terraform.tfvars
- 🔄 How It Works
- Scale-Up Process (3-8 minutes total)
- Scale-Down Process (continuous)
- 📊 Monitoring and Observability
- CloudWatch Logs
- Key Metrics Tracked
- SNS Notifications
- ⚠️ Production Deployment Considerations
- Critical Production Guidelines
- Writer Failover Impact
- Availability Zone Distribution
- Instance Type Selection and Compatibility

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Aurora PostgreSQL Auto-Scaling System Overview

> This automated scaling solution

### Features and capabilities: 🚀 Features

> **Intelligent Scale-Up**: Triggered by

### Architecture and design: 🔍 Architecture Diagram

> ┌─────────────────┐ ┌──────────────────┐ ┌─────────────────┐ │

### Technology and requirements: Prerequisites

> AWS CLI configured with

### Limitations and security: Instance Type Selection and Compatibility

> **Minimum Size Requirements**: Define

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 156,585 |
| Python | 52,262 |
| Shell | 3,445 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- lambda_builds/requirements.txt (capture: captured) — dependency clues: boto3, botocore, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 6
- Forks at capture: 0
- Last updated: 2025-11-28T17:54:03Z
- Last pushed: 2025-11-28T17:53:00Z
- Topics: amazon-aurora, aurora-mysql, aurora-postgresql, auto-scaling, aws, aws-lambda, capacity-management, database, eventbridge, high-availability, multi-az, rds, scaling

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ManagedAutoScaler)
- [README](https://github.com/aws-samples/sample-ManagedAutoScaler/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ManagedAutoScaler/issues)
- [Releases](https://github.com/aws-samples/sample-ManagedAutoScaler/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
