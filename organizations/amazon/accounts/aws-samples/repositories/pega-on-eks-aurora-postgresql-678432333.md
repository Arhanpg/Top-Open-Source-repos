# aws-samples/pega-on-eks-aurora-postgresql

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/pega-on-eks-aurora-postgresql](https://github.com/aws-samples/pega-on-eks-aurora-postgresql)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/pega-on-eks-aurora-postgresql/blob/main/README.md)
- README blob SHA: 805312db76d481eb8c4cbbbc1bffe28420f935fd
- README bytes captured: 13052
- README truncated at capture limit: False
- Repository ID: 678432333
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

 Welcome to blueprint for running Pega platform on Amazon EKS (Tomcat) and Amazon Aurora PostgreSQL using Terraform and Helm. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:15:29+00:00

### Short excerpt (up to 300 words)

> For subsequent installations use STEP 1. Create required 1. Install AWS cli See CONTRIBUTING for more

### README headings

- Deploying Pega on Amazon EKS (Apache Tomcat) and Amazon Aurora PostgreSQL
- Prerequisites :
- Getting Started - Please follow these instructions in sequence
- Output should look like below
- Output should look like below
- Output should look like below
- NOTE: BEFORE YOU BEGIN , Please make sure the Database Password DOES NOT have XMl special characters (& < > " ' ).If any of these special characters are present, rotate the secret in AWS Secrets manager until the rotated secret is free of the Without ensuring this 5 speacil, the installation will fail. See Troubleshooting section for more details
- Note:  For first time installation use --set global.actions.execute=install-deploy flag ( see commands below) This will run pega database installer and  install the rules and database schemas onto Aurora PostgreSQL.
- Note:Database installation will take about 40 minutes.
- First time installation run the following. This will run pega databze installer and deploy pega applications on EKS
- Subsequent installations, run this command. This will skip database installation.
- Output should be like below
- Output should look like this
- Output should look like this
- Troubleshooting and Known issues
- NOTE:  Database password is automatically created by RDS Aurora and stored in secrets manager. This Secret may contain special xml characters (& < > " ' ) which cannot be configured by Tomcat in context.xml file. Rotate the Aurora secrets by going into AWS Secrets Manager --> Select secret created by Aurora --> Rotation Configuration -->  Rotate secrets immediately.
- Note : Rotate the secret until RDS secret is free of (& < > " ' )
- Support & Feedback
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Note:Database installation will take about 40 minutes.

> For subsequent installations use

### Getting started and usage: Getting Started - Please follow these instructions in sequence

> STEP 1. Create required

### Technology and requirements: Prerequisites :

> 1. Install AWS cli

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 531,541 |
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

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 1
- Last updated: 2025-11-03T22:13:45Z
- Last pushed: 2024-09-19T19:00:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/pega-on-eks-aurora-postgresql)
- [README](https://github.com/aws-samples/pega-on-eks-aurora-postgresql/blob/main/README.md)
- [Issues](https://github.com/aws-samples/pega-on-eks-aurora-postgresql/issues)
- [Releases](https://github.com/aws-samples/pega-on-eks-aurora-postgresql/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
