# aws-samples/sample-emr-on-eks-rss

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-emr-on-eks-rss](https://github.com/aws-samples/sample-emr-on-eks-rss)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-emr-on-eks-rss/blob/main/README.md)
- README blob SHA: bfc395de8688687179a255bd17bb4f4cf5602f24
- README bytes captured: 4991
- README truncated at capture limit: False
- Repository ID: 1012995426
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Guidance of how to implement RSS with EMR on EKS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:18:49+00:00

### Short excerpt (up to 300 words)

> Remote Shuffle Service (RSS) provides the capability for Apache Spark applications to store shuffle data on a cluster of remote servers. See more details on

### README headings

- emr-on-eks-rss
- Getting started
- Clone the repo
- Configure Karpenter for Celeborn
- Build Docker images
- Login into Amazon ECR and create private Amazon ECR registry
- Build the Celeborn Server
- Build the Celeborn Worker
- Modify the role in the ec2nodeclass in the Karpenter folder then apply the yamls.
- config celeborn server and replace docker images if needed
- Deploy the chart
- Run tpcds benchmark with Apache Celeborn and Karpenter
- Generating tpcds data
- Run the Benchmark

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: emr-on-eks-rss

> Remote Shuffle Service (RSS) provides the capability for Apache Spark applications to store shuffle data on a cluster of remote servers. See more details on

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Smarty | 6,503 |
| Dockerfile | 4,929 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- charts/celeborn/Chart.yaml (capture: captured)
- docker/celeborn-client/Dockerfile (capture: captured)
- docker/celeborn-server/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2025-09-09T12:59:58Z
- Last pushed: 2025-09-09T12:59:55Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-emr-on-eks-rss)
- [README](https://github.com/aws-samples/sample-emr-on-eks-rss/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-emr-on-eks-rss/issues)
- [Releases](https://github.com/aws-samples/sample-emr-on-eks-rss/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
