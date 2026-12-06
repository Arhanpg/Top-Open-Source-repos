# aws-samples/preventive-security-controls-in-pulumi-iac-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/preventive-security-controls-in-pulumi-iac-pipeline](https://github.com/aws-samples/preventive-security-controls-in-pulumi-iac-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/preventive-security-controls-in-pulumi-iac-pipeline/blob/main/README.md)
- README blob SHA: 5e65e9e6eb2f79b4cac154ee4ecb3af5c1bb7072
- README bytes captured: 15545
- README truncated at capture limit: False
- Repository ID: 475486002
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample code with security policies in Pulumi CrossGuard to implement preventive security checks in Infrastructure pipelines

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:34:17+00:00

### Short excerpt (up to 300 words)

> This document explains the See CONTRIBUTING for more

### README headings

- Implementing Preventive Security Controls in Pulumi Infrastructure-as-Code Pipeline
- Overview
- Introduction
- Deployment structure
- Pulumi Preventive Checks Options
- Custom Policy Pack using Pulumi CrossGuard in Python
- Packaging & Distributing Pulumi CrossGuard Custom Policy packs using AWS CodeArtifact
- Sample Infrastructure-as-Code using Pulumi Python
- Enforcing the checks in AWS CodeBuild
- Metrics for Policy-as-Code Checks
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This document explains the

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 45,411 |
| TypeScript | 1,151 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- custom-policy-crossguard-pkg/pyawsguard/pyproject.toml (capture: captured)
- sample-code/sample-resources/resources/requirements.txt (capture: captured) — dependency clues: pulumi, pulumi-aws
- custom-policy-crossguard-pkg/pyawsguard/src/pyawsguard/requirements.txt (capture: captured) — dependency clues: pulumi-aws, pulumi-policy
- sample-code/sample-resources/checks/awsguard/package.json (capture: captured) — dependency clues: @pulumi/awsguard, @types/node
- sample-code/sample-resources/checks/custom-policy-crossguard/requirements.txt (capture: captured) — dependency clues: pulumi-aws, pulumi_policy

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 12
- Forks at capture: 4
- Last updated: 2025-10-07T16:27:24Z
- Last pushed: 2023-01-04T14:10:28Z
- Topics: aws, awscodeartifact, awscodebuild, awscodepipeline, devops, devsecops, devsecops-best-practices, pulumi-aws, pulumi-crossguard, pulumi-python

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/preventive-security-controls-in-pulumi-iac-pipeline)
- [README](https://github.com/aws-samples/preventive-security-controls-in-pulumi-iac-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/preventive-security-controls-in-pulumi-iac-pipeline/issues)
- [Releases](https://github.com/aws-samples/preventive-security-controls-in-pulumi-iac-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
