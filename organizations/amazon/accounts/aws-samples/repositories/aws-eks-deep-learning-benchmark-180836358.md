# aws-samples/aws-eks-deep-learning-benchmark

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-eks-deep-learning-benchmark](https://github.com/aws-samples/aws-eks-deep-learning-benchmark)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-eks-deep-learning-benchmark/blob/master/README.md)
- README blob SHA: 7ad037f1768edb8c905c15bbf7b9c826233fafd8
- README bytes captured: 10483
- README truncated at capture limit: False
- Repository ID: 180836358
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deep learning benchmark utility and optimization tips on EKS.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T08:39:19+00:00

### Short excerpt (up to 300 words)

> Automated end-to-end benchmarking workflow Argo Workflows is an If you think you’ve

### README headings

- EKS Deep Learning Benchmark Utility
- Features
- High Level Design
- Prerequisite to run benchmarks
- Setup NFS
- Replace ip in the `deploy/benchmark-nfs-volume.yaml` before following step
- Install Argo workflow
- you can forward port to localhost and look at Argo UI
- Setup AWS Credentials
- Setup Github Token
- Setup S3 buckets
- Cluster configuration
- For details, Please check eksctl documentation or API specs.
- https://github.com/weaveworks/eksctl/blob/master/pkg/apis/eksctl.io/v1alpha4/types.go
- If your region has multiple availability zones, you can specify 3 of them.
- NodeGroup holds all configuration attributes that are specific to a nodegroup
- You can have several node group in your cluster.
- Run the benchmmark jobs
- Benchmark Workflow
- Experiment Outputs
- Optimizations
- Sample workload
- Contributing Guidance
- Test Python module locally
- Security disclosures
- Acknowledgements

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features

> Automated end-to-end benchmarking workflow

### Getting started and usage: Install Argo workflow

> Argo Workflows is an

### Limitations and security: Security disclosures

> If you think you’ve

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 52,145 |
| Jsonnet | 15,988 |
| Dockerfile | 4,715 |
| Shell | 1,259 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- images/Dockerfile (capture: captured)
- blog-post-sample/container/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 47
- Forks at capture: 17
- Last updated: 2026-01-02T17:37:42Z
- Last pushed: 2019-08-13T07:37:42Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-eks-deep-learning-benchmark)
- [README](https://github.com/aws-samples/aws-eks-deep-learning-benchmark/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-eks-deep-learning-benchmark/issues)
- [Releases](https://github.com/aws-samples/aws-eks-deep-learning-benchmark/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
