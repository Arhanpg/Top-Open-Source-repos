# aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium](https://github.com/aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium/blob/main/README.md)
- README blob SHA: c7d344c7d8261e9cba0cb83e4ce4487882a5ae15
- README bytes captured: 6588
- README truncated at capture limit: False
- Repository ID: 1215395537
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

End-to-end autonomous driving model training pipeline highly optimized for distributed scale on AWS Trainium clusters.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:10:48+00:00

### Short excerpt (up to 300 words)

> The CloudFormation template provisions AWS account with trn1.32xlarge

### README headings

- End-to-End Autonomous Driving on AWS Trainium
- Architecture
- Prerequisites
- Deploy
- List VPCs (pick one with internet access)
- List subnets in the chosen VPC (pick one with a route to an internet gateway or NAT)
- Run benchmarks
- Train on NAVSIM mini
- On the instance (code is already cloned to /home/ubuntu/end-2end-AI by CloudFormation):
- Clean up
- 1. (Optional) Back up results
- 2. Empty the artifact bucket
- 3. Navigate to the infrastructure directory
- 4. Delete the stack
- 5. (Optional) Empty the access logs bucket
- 6. Delete the access logs bucket
- 7. Delete the artifact bucket
- Key results
- Repository layout
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The CloudFormation template provisions

### Technology and requirements: Prerequisites

> AWS account with trn1.32xlarge

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 92,083 |
| Shell | 27,840 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: diffusers, numpy, timm, torch

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT
- Stars at capture: 5
- Forks at capture: 0
- Last updated: 2026-06-21T16:46:31Z
- Last pushed: 2026-05-29T13:22:43Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium)
- [README](https://github.com/aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-training-e2e-autonomous-driving-on-trainium/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
