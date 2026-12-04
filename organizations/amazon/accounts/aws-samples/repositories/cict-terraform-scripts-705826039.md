# aws-samples/cict-terraform-scripts

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/cict-terraform-scripts](https://github.com/aws-samples/cict-terraform-scripts)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/cict-terraform-scripts/blob/main/README.md)
- README blob SHA: 162778176435f9d6a71cee2b4194320aebc4934c
- README bytes captured: 19803
- README truncated at capture limit: False
- Repository ID: 705826039
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T11:05:46+00:00

### Short excerpt (up to 300 words)

> In this guide, we This directory contains a In this solution architecture, In the last Action

### README headings

- Continuously test Terraform Infrastructure code on AWS with TFlint, Terratest, and Checkov
- Table of Contents
- Introduction
- Target Audience
- UseCase
- Why Infrastructure Testing Matters
- Key Components of the Guide
- 1. Utilizing AWS Developer Tools
- 2. Open-Source Tool Integration
- 3. Building CI/CT Pipelines
- 4. Identify Anomalies and Generate Reports
- <b> Getting Started </b>
- Solution Architecture
- Repository Structure
- `/terraform`
- `/terraform/examples`
- `/terraform/modules`
- CodeBuild Workflow:
- Walkthrough
- Pre-requisites
- 1. Deploy CI/CT  pipeline:
- 2. Review the test code and tune it according to your own preferences
- <b> Action 1 : TF-Lint </b>
- TF-Lint action is used to detect and warn of possible errors that can occur when the command  `terraform apply` is executed.
- <b> Action 2 : TF-Validate </b>
- TF-Validate action validates the syntax and structure of the Terraform configuration files.
- <b> Action 3 : TF-Terratest </b>
- TF-Terratest is used to run Functional tests on the Terraform IaC scripts.
- The E2E test script contains two functions:
- *At the end all the resources are deleted automatically by terratest.*

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> In this guide, we

### Getting started and usage: `/terraform/examples`

> This directory contains a

### Architecture and design: Solution Architecture

> In this solution architecture,

### Limitations and security: TF-Checkov is used to detect security and compliance anomalies in the terraform scripts.

> In the last Action

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 14,549 |
| Shell | 7,353 |
| Smarty | 7,320 |
| Go | 4,051 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- go.mod (capture: captured) — dependency clues: github.com/gruntwork-io/terratest, github.com/stretchr/testify

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 3
- Forks at capture: 1
- Last updated: 2026-04-21T15:37:46Z
- Last pushed: 2023-10-16T20:18:05Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/cict-terraform-scripts)
- [README](https://github.com/aws-samples/cict-terraform-scripts/blob/main/README.md)
- [Issues](https://github.com/aws-samples/cict-terraform-scripts/issues)
- [Releases](https://github.com/aws-samples/cict-terraform-scripts/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
