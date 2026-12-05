# aws-samples/load-test-for-emr-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/load-test-for-emr-on-eks](https://github.com/aws-samples/load-test-for-emr-on-eks)
- Default branch: customer-ws
- README: [Open upstream README](https://github.com/aws-samples/load-test-for-emr-on-eks/blob/customer-ws/README.md)
- README blob SHA: 1a4ac29d584d9a7b4f124f406d8f4ecfa202b981
- README bytes captured: 26021
- README truncated at capture limit: False
- Repository ID: 880212920
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T14:34:23+00:00

### Short excerpt (up to 300 words)

> This project offers an An infra-provision.sh script is See CONTRIBUTING for more

### README headings

- EMR on EKS Load Test Benchmark Utility
- Table of Contents
- Prerequisite
- Set up Test Environment
- Prerequisite - Set Environment Variables
- General
- Locust
- ================================================
- Required variables for infra-provision.sh.
- If skipping the infra setup step, remove this section
- ================================================
- EKS
- EMR on EKS
- Karpenter
- Create Amazon Managed Grafana workspace or not
- =======================================================================
- Create an EKS Cluster with Components Needed (OPTIONAL)
- 1. If needed, modify the following configurations before provisioning the environment
- 2. Start to provision after above customizations are done
- Install Locust Operator on EKS
- create IRSA role and install locust operator
- Get Started
- Prerequisite - Update Job Script
- 1. Run Load Test Locally
- -u or --users, How many users are going to submit jobs concurrently.
- Uses a default wait interval (between 20s-30s per user) before submitting the next job.
- -t or --run-time, The total load test period.
- --emr-script-name, Set by env.sh. Load test job's shell script name.
- --job-azs, Default: None. A list of AZs available in the EKS VPC. When not set, pods in a
- single job may be scheduled across multiple AZs, which could cause data transfer fees

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install Locust Operator on EKS

> This project offers an

### Architecture and design: Create an EKS Cluster with Components Needed (OPTIONAL)

> An infra-provision.sh script is

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 82,879 |
| Python | 23,397 |
| Dockerfile | 1,639 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- locust/Dockerfile (capture: captured)
- locust/requirements.txt (capture: captured) — dependency clues: boto3, botocore, locust, prometheus_client, rich, urllib3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 5
- Last updated: 2026-10-17T04:08:20Z
- Last pushed: 2026-11-13T16:09:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/load-test-for-emr-on-eks)
- [README](https://github.com/aws-samples/load-test-for-emr-on-eks/blob/customer-ws/README.md)
- [Issues](https://github.com/aws-samples/load-test-for-emr-on-eks/issues)
- [Releases](https://github.com/aws-samples/load-test-for-emr-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
