# aws-samples/sample-emr-eks-spark-kerberos-hms

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-emr-eks-spark-kerberos-hms](https://github.com/aws-samples/sample-emr-eks-spark-kerberos-hms)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-emr-eks-spark-kerberos-hms/blob/main/README.md)
- README blob SHA: dd0ec44becc00873bdd56db82c447aa42d72d930
- README bytes captured: 11417
- README truncated at capture limit: False
- Repository ID: 1202338610
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample architecture for running Apache Spark jobs on Amazon EMR on EKS with Kerberos authentication against Microsoft Active Directory and a Hive Metastore backed by Amazon RDS.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T00:16:48+00:00

### Short excerpt (up to 300 words)

> Consider an enterprise data Before deploying this solution,

### README headings

- Implementing Kerberos authentication for Apache Spark jobs on Amazon EMR on EKS to access a Kerberos-enabled Hive Metastore
- Solution Overview
- Prerequisites
- Deployment Guide
- Clone the Repository and Set Up Environment Variables
- Deploy Active Directory Infrastructure
- Verify AD Domain Services are Ready
- Get running instance ID
- Send command to check if AD DS is ready
- Check the result (wait a few seconds for command to complete)
- Deploy EKS Infrastructure
- Configure VPC Peering
- Create Hive Kerberos Service Principals
- Create HMS service principal
- Verify the service principal was created
- Deploy HMS
- Testing the Solution
- Prerequisites for Testing
- Create Spark Service Principal and Generate Configurations
- Submit Test Spark Job
- Monitor job execution
- Check logs
- Kerberos Authentication Evidence
- Cleanup
- Conclusion
- Contributing
- License
- Disclaimer

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Solution Overview

> Consider an enterprise data

### Technology and requirements: Prerequisites

> Before deploying this solution,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 297,045 |
| Smarty | 5,271 |
| Dockerfile | 3,528 |
| Go Template | 2,792 |
| Python | 2,341 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- hive-metastore/chart/Chart.yaml (capture: captured)
- hive-metastore/image/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-04-08T23:02:19Z
- Last pushed: 2026-04-06T22:25:58Z
- Topics: aws, emr-on-eks, hive-metastore, kerberos-authentication, spark

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-emr-eks-spark-kerberos-hms)
- [README](https://github.com/aws-samples/sample-emr-eks-spark-kerberos-hms/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-emr-eks-spark-kerberos-hms/issues)
- [Releases](https://github.com/aws-samples/sample-emr-eks-spark-kerberos-hms/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
