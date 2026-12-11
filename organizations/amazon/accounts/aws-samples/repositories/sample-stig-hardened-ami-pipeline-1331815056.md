# aws-samples/sample-stig-hardened-ami-pipeline

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-stig-hardened-ami-pipeline](https://github.com/aws-samples/sample-stig-hardened-ami-pipeline)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-stig-hardened-ami-pipeline/blob/main/README.md)
- README blob SHA: a383ca4f571292f1b0b4e09e4e2f0743473c308e
- README bytes captured: 60227
- README truncated at capture limit: False
- Repository ID: 1331815056
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Automated EC2 Image Builder pipeline that builds STIG-hardened Amazon Linux 2023 AMIs, validates them with OpenSCAP against a configurable release gate, retains the assessment evidence in Amazon S3, and restricts EC2 launches to approved images with a declarative Allowed AMIs policy.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:28:10+00:00

### Short excerpt (up to 300 words)

> This is sample code, Each build moves through 1. A VPC subnet FIPS is disabled by

### README headings

- Automate STIG-hardened AMI pipelines with OpenSCAP assessment evidence and organization governance
- Overview
- Architecture
- Prerequisites
- Parameters
- Deployment
- Encryption and access logging
- EBS volumes and AMI snapshots
- SNS notifications
- S3 reports and server access logs
- Usage
- Automatic triggering on dependency updates
- Manual triggering
- Retrieving the latest AMI ID
- Cross-account AMI ID consumption
- ~/.aws/config
- Cross-account lookup troubleshooting
- Alternative patterns
- References
- OpenSCAP assessment and release-gate verification
- Release-gate decision artifacts
- Release-gate outcome tags on the AMI
- Finding the evidence for a running instance
- Organization governance with Allowed AMIs
- Restricting launches to pipeline AMIs with an SCP
- Landing zone notes
- Keeping workload accounts on the latest AMI
- Outputs
- Custom build workflow
- Persisting OpenSCAP reports

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This is sample code,

### Architecture and design: Architecture

> Each build moves through

### Technology and requirements: Prerequisites

> 1. A VPC subnet

### Limitations and security: Known limitations

> FIPS is disabled by

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Unknown | Not captured |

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
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-04T23:13:40Z
- Last pushed: 2026-11-04T23:13:35Z
- Topics: amazon-linux-2023, ami, aws, cloudformation, compliance, disa-stig, ec2, ec2-image-builder, golden-image, infrastructure-as-code, openscap, security-hardening, stig

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-stig-hardened-ami-pipeline)
- [README](https://github.com/aws-samples/sample-stig-hardened-ami-pipeline/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-stig-hardened-ami-pipeline/issues)
- [Releases](https://github.com/aws-samples/sample-stig-hardened-ami-pipeline/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
