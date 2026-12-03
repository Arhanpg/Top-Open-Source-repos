# aws-samples/Oracle-monitoring-tool-with-Amazon-Cloudwatch

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/Oracle-monitoring-tool-with-Amazon-Cloudwatch
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-03T14:22:59+00:00

## Project purpose

This monitoring solution can used for Self-Managed Oracle installation on EC2 and RDS Custom for Oracle environment. In both the cases, you have access to the underlying instances/servers.

## Why this project is used

This monitoring solution can used for Self-Managed Oracle installation on EC2 and RDS Custom for Oracle environment. In both the cases, you have access to the underlying instances/servers.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: custommetrics.sh, installer.sh

## Setup and usage

- Installation Process: 1. Identify the EC2 Instance ID from the AWS Console
- Installation Process: 2. Identify the EBS Volumes attached to the instance using
- Installation Process: Check for /rdsdbdata as it is the mount point for the data volumes for the custom environment. Use below command to get the volumeIds:
- Installation Process: 3. Download and install the custom monitoring scripts
- Installation Process: Download the 3 Scripts from this URL in a directory. For example, I created a directory called “automate” under /home/ec2-user and placed all the 3 files.
- Installation Process: home/ec2-user/automate
- Installation Process: -rwxrwxr-x 1 ec2-user ec2-user 3.2K Oct 12 06:47 custommetrics.sh
- Installation Process: -rw-rw-r— 1 ec2-user ec2-user 23K Oct 16 06:29 dash.json

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/Oracle-monitoring-tool-with-Amazon-Cloudwatch/blob/main/README.md
- README SHA: 0b0c09df66feaf285d5c5a843d0e77e00eca6f55
- Manifests: none
- Sampled source files: custommetrics.sh, installer.sh
- Git tree state: captured
- Evidence fingerprint: 6dd2eb448f59c9d6135abb6cbaf542cf250201eed71b7f3d8d204c25ca44ce74

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
