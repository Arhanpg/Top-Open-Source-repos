# aws-samples/sample-code-for-gpu-fractioning-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-code-for-gpu-fractioning-on-eks](https://github.com/aws-samples/sample-code-for-gpu-fractioning-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-code-for-gpu-fractioning-on-eks/blob/main/README.md)
- README blob SHA: 249fc3877aebffdb3aa6b2bc08412985877f8b9d
- README bytes captured: 23009
- README truncated at capture limit: False
- Repository ID: 1435951733
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T22:06:24+00:00

### Short excerpt (up to 300 words)

> ./run.sh install-gpu-operator The values The disposable cluster contains **Pre-provisioned GPU capacity is

### README headings

- NVIDIA Run:ai GPU Fractioning on Amazon EKS
- Architecture
- What the sample proves
- Memory limits and compute modes
- Prerequisites
- AWS account and credentials
- Local tools
- Clone and run
- Configure the walkthrough
- Optional: trusted IPv4 CIDRs for the public EKS API
- EKS_PUBLIC_ACCESS_CIDRS=YOUR_PUBLIC_IPV4/32
- Authentication option 1: named profile
- AWS_PROFILE=my-profile
- Authentication option 2: access keys
- AWS_ACCESS_KEY_ID=YOUR_ACCESS_KEY_ID
- AWS_SECRET_ACCESS_KEY=YOUR_SECRET_ACCESS_KEY
- AWS_SESSION_TOKEN=YOUR_SESSION_TOKEN
- Network access
- Step 1 Create the disposable EKS cluster
- Step 2 Build the custom AL2023 R615 image
- Step 3 Add one G5 worker
- Step 4 Install GPU Operator and inspect the host stack
- Step 5 Establish the whole-GPU baseline
- Step 6 Install KAI Scheduler and GPU Fractioning
- Step 7 Run the positive sharing test
- Step 8 Observe per-Pod GPU memory
- Step 9 Prove the memory limit
- Step 10 Clean up
- Validated component set
- Scope and limitations

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 4 Install GPU Operator and inspect the host stack

> ./run.sh install-gpu-operator The values

### Architecture and design: Architecture

> The disposable cluster contains

### Limitations and security: Scope and limitations

> **Pre-provisioned GPU capacity is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 121,463 |
| HCL | 3,625 |
| Go Template | 1,522 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 1
- Forks at capture: 3
- Last updated: 2026-11-26T15:20:57Z
- Last pushed: 2026-11-18T19:57:46Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-code-for-gpu-fractioning-on-eks)
- [README](https://github.com/aws-samples/sample-code-for-gpu-fractioning-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-code-for-gpu-fractioning-on-eks/issues)
- [Releases](https://github.com/aws-samples/sample-code-for-gpu-fractioning-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
