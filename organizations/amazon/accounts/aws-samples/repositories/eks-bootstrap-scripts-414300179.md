# aws-samples/eks-bootstrap-scripts

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/eks-bootstrap-scripts](https://github.com/aws-samples/eks-bootstrap-scripts)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/eks-bootstrap-scripts/blob/master/README.md)
- README blob SHA: 2ccdaa34f74747e63ec348851d32a8113b404f8f
- README bytes captured: 24278
- README truncated at capture limit: False
- Repository ID: 414300179
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Bootstrap EKS clusters with add on helm charts in automated way

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:39:48+00:00

### Short excerpt (up to 300 words)

> Kubernetes is a powerful Above architecture depicts integration An active AWS account.

### README headings

- Introduction
- Sample Code
- Prerequisites
- Architecture
- Create initial infrastructure
- Steps:
- Package helm charts in ECR
- Publish python bootstrap cli package to AWS CodeArtifact
- Contexts
- Environment Variables used by bootstrap-cli
- Steps:
- Create EKS cluster
- Create EFS file system
- Create IAM roles
- Create bootstrap stage
- Steps:
- Cleanup
- Conclusion
- Contributors

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> Kubernetes is a powerful

### Architecture and design: Architecture

> Above architecture depicts integration

### Technology and requirements: Prerequisites

> An active AWS account.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 27,035 |
| Shell | 7,514 |
| Mustache | 1,785 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- 02_bootstrap-scripts-python/pyproject.toml (capture: captured)
- 02_bootstrap-scripts-python/requirements.txt (capture: captured) — dependency clues: deepmerge, jsonpath-ng, ruamel.yaml
- 02_bootstrap-scripts-python/setup.py (capture: captured)
- 01_eks-bootstrap-helm/stable/helm/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2026-01-22T00:30:03Z
- Last pushed: 2023-03-02T17:33:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/eks-bootstrap-scripts)
- [README](https://github.com/aws-samples/eks-bootstrap-scripts/blob/master/README.md)
- [Issues](https://github.com/aws-samples/eks-bootstrap-scripts/issues)
- [Releases](https://github.com/aws-samples/eks-bootstrap-scripts/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
