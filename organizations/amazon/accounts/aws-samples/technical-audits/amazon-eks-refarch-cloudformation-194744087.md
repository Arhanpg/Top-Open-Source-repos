# aws-samples/amazon-eks-refarch-cloudformation

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-refarch-cloudformation
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T20:57:54+00:00

## Project purpose

Reference architecture of Amazon EKS cloudformation templates and AWS CDK samples

## Why this project is used

Reference architecture of Amazon EKS cloudformation templates and AWS CDK samples

## Core features

- [x] Creates both Amazon EKS cluster and NodeGroup in a single cloudformatoin template with nested stacks.: [x] Creates both Amazon EKS cluster and NodeGroup in a single cloudformatoin template with nested stacks.
  - Evidence: README.md#Features
- [x] Abstracts away the CLI control in the Makefile - simply make create-eks-cluster, make update-eks-cluster and make delete-eks-cluster. That's all.: [x] Abstracts away the CLI control in the Makefile - simply make create-eks-cluster, make update-eks-cluster and make delete-eks-cluster. That's all.
  - Evidence: README.md#Features
- [x] Fully support the latest Autoscaling Group features to hybrid on-demand and spot instances with mixed types and purchase options.: [x] Fully support the latest Autoscaling Group features to hybrid on-demand and spot instances with mixed types and purchase options.
  - Evidence: README.md#Features
- [x] The cloudformation stack will help you automate the configuration on aws-auth-cm **ConfigMap** with AWS Lambda-backed custom resource.: [x] The cloudformation stack will help you automate the configuration on aws-auth-cm **ConfigMap** with AWS Lambda-backed custom resource.
  - Evidence: README.md#Features
- [x] No need to provision SpotFleet anymore.: [x] No need to provision SpotFleet anymore.
  - Evidence: README.md#Features
- [x] On-demand instances will have node label **lifecycle=OnDemand**: [x] On-demand instances will have node label **lifecycle=OnDemand**
  - Evidence: README.md#Features
- [x] Spot instances will have node label **lifecycle=Ec2Spot** and a **spotInstance=true:PreferNoSchedule** taint: [x] Spot instances will have node label **lifecycle=Ec2Spot** and a **spotInstance=true:PreferNoSchedule** taint
  - Evidence: README.md#Features
- [x] **NVIDIAGPU=1** node label will be created for all GPU instances on nodegroup creation: [x] **NVIDIAGPU=1** node label will be created for all GPU instances on nodegroup creation
  - Evidence: README.md#Features
- [x] support passing ExtraNodeLabels(#3): [x] support passing ExtraNodeLabels(#3)
  - Evidence: README.md#Features
- [x] Support private subnets: [x] Support private subnets
  - Evidence: README.md#Features
- [x] Support non-RFC1918 IP/CIDR VPC subnets: [x] Support non-RFC1918 IP/CIDR VPC subnets
  - Evidence: README.md#Features
- [x] Select the latest EKS-optimized AMI for Amazon Linux from a Lambda-backed cloudformaiton custom resource. This help you always use the latest EKS-Optimized : [x] Select the latest EKS-optimized AMI for Amazon Linux from a Lambda-backed cloudformaiton custom resource. This help you always use the latest EKS-Optimized AMI.
  - Evidence: README.md#Features
- [x] Support **awslabs/amazon-eks-serverless-drainer** to help you drain the pods on terminating spot instances to protect your online workload. Just pass Enable: [x] Support **awslabs/amazon-eks-serverless-drainer** to help you drain the pods on terminating spot instances to protect your online workload. Just pass EnableNodeDrainer=yes to the make command to install the plug-in straight from SAR.
  - Evidence: README.md#Features
- [x] Support the latest **Amazon EC2 Instance Connect** with web SSH capabilities(details): [x] Support the latest **Amazon EC2 Instance Connect** with web SSH capabilities(details)
  - Evidence: README.md#Features

## Technology stack

- Languages: Makefile, TypeScript, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/jest, @types/node, @typescript-eslint/eslint-plugin, @typescript-eslint/parser, aws-cdk, aws-cdk-lib, constructs, esbuild, eslint, eslint-import-resolver-node, eslint-import-resolver-typescript, eslint-plugin-import, jest, jest-junit, json-schema, npm-check-updates, projen, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/main.ts, .projenrc.js

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-refarch-cloudformation/blob/main/README.md
- README SHA: 44885b8f29d7c603c209a9851ee1529152996745
- Manifests: Makefile, package.json
- Sampled source files: src/main.ts, .projenrc.js
- Git tree state: captured
- Evidence fingerprint: 1f3eba40468528b598777b30cac9fc0508acd070037032f35fe15ef461f5cbe3

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
