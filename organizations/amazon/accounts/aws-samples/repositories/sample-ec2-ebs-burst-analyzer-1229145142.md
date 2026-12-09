# aws-samples/sample-ec2-ebs-burst-analyzer

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-ec2-ebs-burst-analyzer](https://github.com/aws-samples/sample-ec2-ebs-burst-analyzer)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-ec2-ebs-burst-analyzer/blob/main/README.md)
- README blob SHA: 88c194134e809bc2e41647aa8e76586e080beec5
- README bytes captured: 6175
- README truncated at capture limit: False
- Repository ID: 1229145142
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T23:44:24+00:00

### Short excerpt (up to 300 words)

> pip install -r requirements.txt EC2 instances below certain Python 3.8+ boto3 AWS The simulation models burst

### README headings

- Amazon EC2 EBS Burst Credit Simulator
- How it works
- Prerequisites
- Installation
- Usage
- Basic: simulate r6i.large against your instance's last 28 days of 5-minute data
- By Name tag instead of instance ID
- Use Sum statistic for tighter accuracy (less conservative than default Maximum)
- 1-minute granularity (auto-clamped to 15 days of retention)
- Add a 20% IO safety margin (useful when downsizing memory, which can increase IO)
- Verbose: print per-interval simulation table
- Parameters
- Understanding the output
- Maximum vs Sum statistic
- Limitations
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Installation

> pip install -r requirements.txt

### Architecture and design: How it works

> EC2 instances below certain

### Technology and requirements: Prerequisites

> Python 3.8+ boto3 AWS

### Limitations and security: Limitations

> The simulation models burst

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 28,959 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-18T16:31:25Z
- Last pushed: 2026-05-28T17:04:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-ec2-ebs-burst-analyzer)
- [README](https://github.com/aws-samples/sample-ec2-ebs-burst-analyzer/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-ec2-ebs-burst-analyzer/issues)
- [Releases](https://github.com/aws-samples/sample-ec2-ebs-burst-analyzer/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
