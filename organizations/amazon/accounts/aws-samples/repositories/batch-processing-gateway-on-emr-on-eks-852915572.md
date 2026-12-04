# aws-samples/batch-processing-gateway-on-emr-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/batch-processing-gateway-on-emr-on-eks](https://github.com/aws-samples/batch-processing-gateway-on-emr-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/batch-processing-gateway-on-emr-on-eks/blob/main/README.md)
- README blob SHA: 92d262de644627905d5e0adda93808d7b2f54551
- README bytes captured: 12037
- README truncated at capture limit: False
- Repository ID: 852915572
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Use Batch Processing Gateway to automate job management in multi-cluster Amazon EMR on EKS environments

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T09:28:09+00:00

### Short excerpt (up to 300 words)

> This repository accompanies the Before deploying this solution, Although BPG offers significant

### README headings

- Use Batch Processing Gateway to automate job management in multi-cluster Amazon EMR on EKS environments
- 1. Introduction
- 2. Problem Statement
- 3. Limitations
- 4. Solution Overview
- 5. Prerequisites
- 6. Clone the repos
- Batch Processing Gateway on EMR on EKS
- Batch Processing Gateway
- 7. Deploy the solution
- 1. [Setup Amazon EMR on EKS clusters and run Spark jobs with the Spark operator](emr-on-eks/README.md)
- 2. [Setup Batch Processing Gateway on Amazon EKS and Submit Spark jobs to Amazon EMR on EKS clusters](bpg/README.md)
- 8. Testing the solution
- 1. Set the kubectl context to ```bpg``` cluster
- 2. Identify the ```bpg``` pod name
- 3. Exec into the ```bpg``` pod and submit multple Spark jobs using ```curl``` command
- 4. Verify that the jobs are running in the EMR cluster ```spark-cluster-a``` and ```spark-cluster-b```
- 9. Cleanup
- Delete Amazon EMR on EKS Virtual Cluster
- Delete the IAM Role
- Delete RDS Instance and DB
- Delete the bpg-rds-securitygroup security group and bpg-rds-subnetgroup subnet group
- Delete Amazon EKS clusters
- Delete bpg ECR repository:
- Delete Keypairs
- 10. Contributing
- 11. License
- 12. Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: 1. Introduction

> This repository accompanies the

### Technology and requirements: 5. Prerequisites

> Before deploying this solution,

### Limitations and security: 3. Limitations

> Although BPG offers significant

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Java | 24,748 |
| Shell | 18,127 |
| Dockerfile | 1,419 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- bpg/Dockerfile (capture: captured)
- bpg/pom.xml (capture: captured) — dependency clues: aws-java-sdk-bom, aws-java-sdk-s3, aws-java-sdk-sts, bpg, commons-math3, dropwizard-auth, dropwizard-core, dropwizard-dependencies, dropwizard-testing, google-cloud-storage, h2, hibernate-validator, jackson-annotations, jakarta.validation-api, java-jwt, jdbi3-core, kubernetes-client, libraries-bom, maven-antrun-plugin, maven-compiler-plugin

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 3
- Last updated: 2026-06-25T07:28:53Z
- Last pushed: 2026-05-06T14:19:11Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/batch-processing-gateway-on-emr-on-eks)
- [README](https://github.com/aws-samples/batch-processing-gateway-on-emr-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/batch-processing-gateway-on-emr-on-eks/issues)
- [Releases](https://github.com/aws-samples/batch-processing-gateway-on-emr-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
