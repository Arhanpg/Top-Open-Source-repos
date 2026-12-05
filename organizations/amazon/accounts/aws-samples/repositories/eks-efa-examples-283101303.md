# aws-samples/eks-efa-examples

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/eks-efa-examples](https://github.com/aws-samples/eks-efa-examples)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/eks-efa-examples/blob/master/README.md)
- README blob SHA: 485ddf1e179e536f9af01b7bc97754656ab20813
- README bytes captured: 23124
- README truncated at capture limit: False
- Repository ID: 283101303
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Running High Performance Computing (HPA) applications on EKS using Elastic Fabric Adapter (EFA). 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:43:47+00:00

### Short excerpt (up to 300 words)

> curl -O https://s3-us-west-2.amazonaws.com/aws-efa-installer/aws-efa-installer-${EFA_VERSION}.tar.gz tar Create an EFA-enabled security

### README headings

- This repo has been deprecated in favor of https://github.com/aws-samples/aws-efa-eks
- Getting started with EFA on EKS
- EFA Basics
- Kubernetes and EKS Basics
- Abstract
- Step 1: Create EKS cluster
- Step 2: Prepare an EFA-enable security group
- Step 3: Launch EKS nodes into cluster
- Step 4: Verify EFA is enabled in nodes
- Set EFA version
- Download and install EFA driver
- Step 5: Build Dockerfile
- Step 6: Install Kubeflow MPI-Operator
- Step 7: Run Multi-node NCCL Performance Test on EKS cluster for verifying EFA
- nThread 1 nGpus 1 minBytes 8 maxBytes 2147483648 step: 2(factor) warmup iters: 5 iters: 1000 validation: 1
- Using devices
- Rank  0 Pid     14 on ip-192-168-2-54 device  0 [0x00] Tesla V100-SXM2-32GB
- Rank  1 Pid     14 on ip-192-168-16-52 device  0 [0x00] Tesla V100-SXM2-32GB
- out-of-place                       in-place
- size         count    type   redop     time   algbw   busbw  error     time   algbw   busbw  error
- (B)    (elements)                     (us)  (GB/s)  (GB/s)            (us)  (GB/s)  (GB/s)
- Out of bounds values : 0 OK
- Avg bus bandwidth    : 1.16154
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Download and install EFA driver

> curl -O https://s3-us-west-2.amazonaws.com/aws-efa-installer/aws-efa-installer-${EFA_VERSION}.tar.gz tar

### Limitations and security: Step 2: Prepare an EFA-enable security group

> Create an EFA-enabled security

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

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 8
- Forks at capture: 7
- Last updated: 2026-02-04T22:51:49Z
- Last pushed: 2021-03-26T18:04:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/eks-efa-examples)
- [README](https://github.com/aws-samples/eks-efa-examples/blob/master/README.md)
- [Issues](https://github.com/aws-samples/eks-efa-examples/issues)
- [Releases](https://github.com/aws-samples/eks-efa-examples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
