# aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust](https://github.com/aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust/blob/main/README.md)
- README blob SHA: 8dd5036be8cf832eb699428f01f40b92b473c5c7
- README bytes captured: 21252
- README truncated at capture limit: False
- Repository ID: 437713330
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

This repository contains example code for creating EKS clusters and installing necessary addons such as Cluster Autoscaler and AWS Load Balancer Controller and Locust.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T14:35:59+00:00

### Short excerpt (up to 300 words)

> More and more customers For load testing on Install CLI tools and See CONTRIBUTING for more

### README headings

- Load testing your workload running on Amazon EKS with Locust
- Table of content
- Introduction
- Overview of solution
- Groundwork
- Prerequisites
- Provisioning EKS clusters
- Installing basic addon charts
- Installing a Sample Application Helm Chart
- Walkthrough
- STEP 1. Install Locust
- _Switch kubernetes context to run commands on the locust cluster:_
- Unset context - Optional
- Set context of locust cluster
- Check
- Like this..
- <IAM_ROLE>@awsblog-loadtest-locust.<TARGET_REGION>.eksctl.io
- _Add Delivery Hero public chart repo:_
- Helm chart repo setting
- Check
- _Write a `locustfile.py` file:_
- Execute in root of repository, and maybe this file has existed.
- Check
- Install and configure Locust with locustfile.py
- Create ConfigMap 'eks-loadtest-locustfile' from the locustfile.py created above
- Install Locust Helm chart
- STEP 2. Expose Locust via ALB
- Move to the root of directory
- Create Ingress using ALB
- STEP 3. Check out the Locust dashboard

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Introduction

> More and more customers

### Getting started and usage: Installing basic addon charts

> For load testing on

### Technology and requirements: Prerequisites

> Install CLI tools and

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Smarty | 1,852 |
| Python | 355 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- groundwork/install-sample-app/workload-chart/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 39
- Forks at capture: 10
- Last updated: 2026-06-04T16:25:01Z
- Last pushed: 2022-04-25T22:29:07Z
- Topics: eks, loadtest, locust, locust-cluster

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust)
- [README](https://github.com/aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust/blob/main/README.md)
- [Issues](https://github.com/aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust/issues)
- [Releases](https://github.com/aws-samples/Load-testing-your-workload-running-on-Amazon-EKS-with-Locust/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
