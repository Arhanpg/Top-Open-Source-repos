# aws-samples/hive-emr-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/hive-emr-on-eks](https://github.com/aws-samples/hive-emr-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/hive-emr-on-eks/blob/main/README.md)
- README blob SHA: 47621274069458d589bccd8575ec6565268cb5f7
- README bytes captured: 29144
- README truncated at capture limit: False
- Repository ID: 468964083
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:22:02+00:00

### Short excerpt (up to 300 words)

> 1. Connect remote Hive NOTE: HMS helm chart

### README headings

- RDS as Hive metastore for EMR on EKS
- Spark Examples
- Key Artifacts
- Deploy Infrastructure
- Prerequisites
- CloudFormation Deployment
- Customization
- OPTIONAL: create the bucket where customized code will reside
- Upload deployment assets to the S3 bucket
- CDK Deployment
- Post-deployment
- 1.1 Connect Hive metastore via JDBC
- 1.2 Submit hivejdbc.py job to EMR on EKS
- 2.1 Connect Hive metastore via thrift service hosted on EMR on EC2
- 2.2 Submit hivethrift_emr.py job to EMR on EKS
- 3.1 Connect Hive metastore via thrift service hosted on EKS
- 3.2 Submit hivethrift_eks.py job to EMR on EKS
- 4.1 Run the thrift service as a sidecar in Spark Driver's pod
- 4.1.1 Prerequisites
- 4.1.1.1 Kubernetes External Secrets controller
- does it exist?
- 4.1.1.2 EMR on EKS Sidecar Configuration
- Using ConfigMaps (Optional - only if not using built-in templates)
- get remote metastore RDS secret name
- download the config and apply to EKS
- 4.1.2 HMS Sidecar Pod Templates
- read from files
- 4.2 Submit sidecar_hivethrift_eks.py job to EMR on EKS
- test HMS sidecar on EKS
- 5. Hudi + Remote Hive metastore integration

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Spark Examples

> 1. Connect remote Hive

### Technology and requirements: Prerequisites

> NOTE: HMS helm chart

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 43,290 |
| Shell | 30,971 |
| Dockerfile | 7,884 |
| Go Template | 7,628 |
| JavaScript | 6,870 |
| Smarty | 2,473 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured)
- setup.py (capture: captured)
- docker/Dockerfile (capture: captured)
- hive-metastore-chart/Chart.yaml (capture: captured)
- deployment/cdk-solution-helper/package.json (capture: captured) — dependency clues: aws-cdk, fs
- deployment/cdk-solution-helper/node_modules/aws-cdk/package.json (capture: captured) — dependency clues: @aws-cdk/cdk-build-tools, @aws-cdk/cloud-assembly-schema, @aws-cdk/cloudformation-diff, @aws-cdk/cx-api, @aws-cdk/pkglint, @aws-cdk/region-info, @jsii/check-node, @octokit/rest, @types/archiver, @types/fs-extra, @types/glob, @types/jest, @types/mockery, @types/promptly, @types/semver, @types/sinon, @types/source-map-support, @types/table, @types/uuid, @types/wrap-ansi

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 9
- Last updated: 2026-03-04T11:42:13Z
- Last pushed: 2026-07-28T02:48:50Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/hive-emr-on-eks)
- [README](https://github.com/aws-samples/hive-emr-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/hive-emr-on-eks/issues)
- [Releases](https://github.com/aws-samples/hive-emr-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
