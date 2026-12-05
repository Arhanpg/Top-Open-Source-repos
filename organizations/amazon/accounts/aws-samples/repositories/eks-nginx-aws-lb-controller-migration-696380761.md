# aws-samples/eks-nginx-aws-lb-controller-migration

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/eks-nginx-aws-lb-controller-migration](https://github.com/aws-samples/eks-nginx-aws-lb-controller-migration)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/eks-nginx-aws-lb-controller-migration/blob/main/README.md)
- README blob SHA: 35ed3c7c12931739fee2042fec8d24336103fa11
- README bytes captured: 4136
- README truncated at capture limit: False
- Repository ID: 696380761
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This project demonstrates how to migrate your EKS cluster from NGINX Ingress Controller to AWS Load Balancer Controller

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:52:38+00:00

### Short excerpt (up to 300 words)

> run the following command 1. Install AWS cli See CONTRIBUTING for more

### README headings

- Migrating from NGINX Ingress Controller to AWS Load Balancer Controller
- Solution Overview
- Prerequisites :
- Getting Started - Please follow these instructions in sequence
- STEP 1 : Create required Infrastructure using terraform (Create EKS Cluster + Deploy NGINX Ingress Controller + Deploy AWS Load Balancer Controller )
- Infrastructure creation will take about 20 minutes.
- Output should look like below
- Configure access to the cluster
- STEP 2: Deploy Application ( 2048 game). This will deploy application pods, services and 2 ingress objects , one for nginx ingress controller and other ingress object for AWS Application Load Balancer Controller
- Output should look like below
- STEP 3: Application game-2048 can now be accessed from 2 paths 1/ via Classic Loadbalancer url + NGINX  2/ via Application Load Balancer url ( see the Solution Overview diagram above)
- Output should look like below
- STEP 4: Manage migration from CLB to ALB url using DNS entries. Use DNS routing Policy (such as Weighted routing) to  incrementally shift traffic from CLB to ALB.
- STEP 5 : Destroy
- Support & Feedback
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: STEP 3: Application game-2048 can now be accessed from 2 paths 1/ via Classic Loadbalancer url + NGINX  2/ via Application Load Balancer url ( see the Solution Overview diagram above)

> run the following command

### Technology and requirements: Prerequisites :

> 1. Install AWS cli

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 518,834 |
| Smarty | 4,919 |
| Mustache | 1,799 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- modules/kubernetes-addons/adot-collector-haproxy/otel-config/Chart.yaml (capture: captured)
- modules/kubernetes-addons/adot-collector-java/otel-config/Chart.yaml (capture: captured)
- modules/kubernetes-addons/adot-collector-memcached/otel-config/Chart.yaml (capture: captured)
- modules/kubernetes-addons/adot-collector-nginx/otel-config/Chart.yaml (capture: captured)
- modules/kubernetes-addons/cert-manager/cert-manager-ca/Chart.yaml (capture: captured)
- modules/kubernetes-addons/cert-manager/cert-manager-letsencrypt/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: Apache-2.0
- Stars at capture: 3
- Forks at capture: 2
- Last updated: 2026-01-22T00:51:52Z
- Last pushed: 2023-09-25T17:54:04Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/eks-nginx-aws-lb-controller-migration)
- [README](https://github.com/aws-samples/eks-nginx-aws-lb-controller-migration/blob/main/README.md)
- [Issues](https://github.com/aws-samples/eks-nginx-aws-lb-controller-migration/issues)
- [Releases](https://github.com/aws-samples/eks-nginx-aws-lb-controller-migration/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
