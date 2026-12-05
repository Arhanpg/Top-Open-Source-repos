# aws-samples/emr-on-eks-benchmark

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/emr-on-eks-benchmark](https://github.com/aws-samples/emr-on-eks-benchmark)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/emr-on-eks-benchmark/blob/main/README.md)
- README blob SHA: 6bea8da451c2941ba29d5808d75eefbe0bab69b9
- README bytes captured: 9963
- README truncated at capture limit: False
- Repository ID: 458397385
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T01:09:04+00:00

### Short excerpt (up to 300 words)

> This repository provides a general tool to benchmark Spark performance. It supports Spark 2.x, Spark 3.x, and Spark 4.x (scala2.13), along with the corresponding Scala

### README headings

- Spark on Kubernetes benchmark utility
- Prerequisite
- Set up test environment
- Build benchmark utility docker image
- stay in the project root directory
- Login to ECR
- One-off task: create new ECR repositories
- Build multi-platform Spark base image
- Build multi-platform benchmark utility based on the Spark
- get EMR on EKS public image as a base
- build and push a multi-platform custom image based on EMR Spark base image
- Run Benchmark
- Generate the TCP-DS data (OPTIONAL)
- Run TPC-DS benchmark for OSS Spark on EKS
- start the benchmark test job
- Run EMR on EKS benchmark
- set EMR virtual cluster name, change the region if needed
- Run EMR 7.12 RAPIDS GPU benchmark
- 3TB dataset
- 10TB dataset
- 30TB dataset
- Benchmark for EMR on EC2
- Download the jar and ignore the warning message
- you are logged in to the container now, find the jar file
- Upload to s3
- Step type: Spark Application
- JAR location: s3://$S3BUCKET/eks-spark-benchmark-assembly-1.0.jar
- Spark-submit options:
- Arguments:
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Introduction: Spark on Kubernetes benchmark utility

> This repository provides a general tool to benchmark Spark performance. It supports Spark 2.x, Spark 3.x, and Spark 4.x (scala2.13), along with the corresponding Scala

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Scala | 1,875,925 |
| R | 27,492 |
| Python | 18,840 |
| Shell | 11,294 |
| Dockerfile | 5,677 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- docker/benchmark-util/Dockerfile (capture: captured)
- docker/emr-jdk11/Dockerfile (capture: captured)
- docker/hadoop-aws-3.3.1/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 34
- Forks at capture: 20
- Last updated: 2026-10-20T01:12:46Z
- Last pushed: 2026-11-23T01:05:13Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/emr-on-eks-benchmark)
- [README](https://github.com/aws-samples/emr-on-eks-benchmark/blob/main/README.md)
- [Issues](https://github.com/aws-samples/emr-on-eks-benchmark/issues)
- [Releases](https://github.com/aws-samples/emr-on-eks-benchmark/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
