# aws-samples/aws-hybrid-eksd-dev-sandbox

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-hybrid-eksd-dev-sandbox](https://github.com/aws-samples/aws-hybrid-eksd-dev-sandbox)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-hybrid-eksd-dev-sandbox/blob/main/README.md)
- README blob SHA: fb457ed8fbf6653b601ef200c15ebb196f8c8228
- README bytes captured: 71096
- README truncated at capture limit: False
- Repository ID: 511689637
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T16:56:51+00:00

### Short excerpt (up to 300 words)

> Let's get started by In this project, you'll An AWS account with export DBCLUSTER_SECURITY_GROUP_ID=$(aws ec2 create-security-group

### README headings

- Building sandbox environments with EKS Distro using the AWS CDK to enable application development for hybrid EKS environments
- EKS Distro coming to the rescue
- Contributors
- A 10,000-foot view of the Hybrid-EKS development environment architecture
- Content
- Hybrid EKS development environment architecture
- 1. Getting our hands dirty with EKS Distro and AWS CDK
- Prerequisites
- Setup
- a. Create and configure an AWS Cloud9 environment
- b. Clone the Hybrid-EKS development environment sample code repository and install dependencies
- Installing kubectl (1.22)
- c. Getting to know the EKS Distro CDK app
- d. Set up AWS CDK in the AWS Cloud9 workspace
- e. Changing AWS CDK app parameters before deploying stacks
- User Data (REQUIRED)
- Environment variables changes (OPTIONAL)
- AWS CDK context values (REQUIRED)
- f. Building and deploying the EKS Distro CDK app
- g. Accessing the EKS Distro environment
- Output
- Keys and Access
- h. Validating Cluster DNS Configuration (OPTIONAL)
- i. Validating cluster deployment (OPTIONAL)
- Wait for the EKS-D cluster to come up
- j. Scaling out your EKS Distro cluster (OPTIONAL)
- EKS Distro kubeconfig setup
- 2. Spinning up an EKS cluster on AWS Cloud
- Installing eksctl
- 3. Building and Deploying a REST API with Node.js, Express, and Amazon DocumentDB

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: b. Clone the Hybrid-EKS development environment sample code repository and install dependencies

> Let's get started by

### Architecture and design: A 10,000-foot view of the Hybrid-EKS development environment architecture

> In this project, you'll

### Technology and requirements: Prerequisites

> An AWS account with

### Limitations and security: Create a security group for the Movies DB in Amazon DocumentDB and assign an inbound rule for the cluster port

> export DBCLUSTER_SECURITY_GROUP_ID=$(aws ec2 create-security-group

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 17,388 |
| TypeScript | 7,146 |
| JavaScript | 4,667 |
| Dockerfile | 686 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- node-rest-api/Dockerfile (capture: captured)
- node-rest-api/package.json (capture: captured) — dependency clues: body-parser, cors, dotenv, express, mongoose, nodemon
- cdk/cdk-eksdistro/package.json (capture: captured) — dependency clues: @types/jest, @types/node, @types/prettier, aws-cdk, aws-cdk-lib, cdk-ec2-key-pair, constructs, jest, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-01-22T00:22:10Z
- Last pushed: 2024-12-16T21:28:31Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-hybrid-eksd-dev-sandbox)
- [README](https://github.com/aws-samples/aws-hybrid-eksd-dev-sandbox/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-hybrid-eksd-dev-sandbox/issues)
- [Releases](https://github.com/aws-samples/aws-hybrid-eksd-dev-sandbox/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
