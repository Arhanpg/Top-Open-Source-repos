# aws-samples/aws-do-simnet

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-do-simnet](https://github.com/aws-samples/aws-do-simnet)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-do-simnet/blob/main/README.md)
- README blob SHA: ae9a8e790c93425b396b514b0c19db1b9fe423a5
- README bytes captured: 274630
- README truncated at capture limit: False
- Repository ID: 415076637
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T07:59:19+00:00

### Short excerpt (up to 300 words)

> The SimNet examples SimNet_examples.tar.gz The infrastructure needed to To successfully complete all

### README headings

- Run NVIDIA SimNet on AWS EKS (aws-do-simnet)
- Prerequisites
- Conventions
- Architecture
- 1) Setup Infrastructure
- 1.1) Provision EKS Cluster
- 1.1.1) Clone source repositories
- 1.1.1.1) [aws-do-simnet](https://github.com/aws-samples/aws-do-simnet)
- 1.1.1.2) [aws-do-eks](https://github.com/aws-samples/aws-do-eks)
- 1.1.2) Build container image
- 1.1.3) Run container
- 1.1.4) Configure cluster
- 1.1.5) Exec into container
- 1.1.6) Configure AWS CLI
- 1.1.7) Create EKS cluster
- 1.1.8) Scale cluster nodegroups
- 1.1.9) Verify cluster readiness
- 1.2) Deploy capabilities to EKS cluster
- 1.2.1) GPU Monitoring
- 1.2.1.1) NVIDIA SMI Daemonset (Optional)
- 1.2.1.2) GPU Metrics (Optional)
- 1.2.2) Kubeflow MPI Operator
- 1.2.3) FSX CSI driver
- 2) Download NVIDIA SimNet
- 2.1) Required downloads
- 2.2) Optional downloads
- 3) Upload SimNet artifacts to AWS
- 3.1) Docker Container
- 3.1.1) load the tar file to create a local Docker image
- 3.1.2) edit file `simnet-efa/.env` and define your ECR registry by modifying line 13

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 3.2 Examples

> The SimNet examples SimNet_examples.tar.gz

### Architecture and design: Architecture

> The infrastructure needed to

### Technology and requirements: Prerequisites

> To successfully complete all

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 12,089 |
| Dockerfile | 3,138 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- simnet-efa/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2025-01-08T18:17:27Z
- Last pushed: 2021-10-08T17:46:57Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-do-simnet)
- [README](https://github.com/aws-samples/aws-do-simnet/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-do-simnet/issues)
- [Releases](https://github.com/aws-samples/aws-do-simnet/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
