# aws-samples/tgb-alb-multiple-eks-clusters

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/tgb-alb-multiple-eks-clusters](https://github.com/aws-samples/tgb-alb-multiple-eks-clusters)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/tgb-alb-multiple-eks-clusters/blob/main/README.md)
- README blob SHA: ba1605c65a43b80cc365229e41a8919244d72f45
- README bytes captured: 11922
- README truncated at capture limit: False
- Repository ID: 720238280
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T11:09:35+00:00

### Short excerpt (up to 300 words)

> source config_files/aws_load_balancer_controller_cluster1.sh If you [ ] A machine The node security group

### README headings

- How to leverage Application Load Balancer's advanced request routing to route application traffic across multiple Amazon EKS Clusters
- Prerequisites
- Solution
- Step 1 - Clone this GitHub repo to your machine:
- Step 2 - Create CloudFormation Stack:
- Step 3 - Check the status of the CloudFormation stack:
- Step 4 - Set environment variables:
- Step 5 - Embed environment variables into the eksctl cluster config file for `cluster1`:
- Step 6 - Create `cluster1`:
- Step 7 - Update `kubeconfig` file to access `cluster1`:
- Step 8 - Install AWS Load Balancer Controller on `cluster1`:
- Step 9 - Deploy the application pods and service on `cluster1`:
- Step 10 - Create `TargetGroupBinding` custom resource on `cluster1`:
- Step 11 - Verify the Pods in `cluster1` are registered as Targets in `TargetGroup1` on ALB:
- Step 12 - Add ingress rule to the worker node security group for `cluster1`:
- Step 13 - Verify access to the `service1`:
- Step 14 - Embed environment variables into the eksctl cluster config file for `cluster2`:
- Step 15 - Create `cluster2`:
- Step 16 - Update `kubeconfig` file to access `cluster2`:
- Step 17 - Install AWS Load Balancer Controller on `cluster2`:
- Step 18 - Deploy the application pods and service on `cluster2`:
- Step 19 - Create `TargetGroupBinding` custom resource on `cluster2`:
- Step 20 - Verify the Pods in `cluster2` are registered as Targets in `TargetGroup2` on ALB:
- Step 21 - Add ingress rule to the worker node security group for `cluster2`:
- Step 22 - Verify access to the `service2`:
- Clean-up
- Step 1 - Delete `cluster1`:
- Step 2 - Delete `cluster2`:
- Step 3 - Delete CloudFormation stack `awsblogstack`:
- Security

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 8 - Install AWS Load Balancer Controller on `cluster1`:

> source config_files/aws_load_balancer_controller_cluster1.sh If you

### Technology and requirements: Prerequisites

> [ ] A machine

### Limitations and security: Step 12 - Add ingress rule to the worker node security group for `cluster1`:

> The node security group

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 3,157 |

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
- Stars at capture: 3
- Forks at capture: 0
- Last updated: 2026-08-27T01:38:02Z
- Last pushed: 2025-07-03T14:39:44Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/tgb-alb-multiple-eks-clusters)
- [README](https://github.com/aws-samples/tgb-alb-multiple-eks-clusters/blob/main/README.md)
- [Issues](https://github.com/aws-samples/tgb-alb-multiple-eks-clusters/issues)
- [Releases](https://github.com/aws-samples/tgb-alb-multiple-eks-clusters/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
