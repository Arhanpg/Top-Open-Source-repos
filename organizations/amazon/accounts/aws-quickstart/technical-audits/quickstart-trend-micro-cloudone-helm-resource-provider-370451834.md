# aws-quickstart/quickstart-trend-micro-cloudone-helm-resource-provider

- Company: Amazon
- Account: aws-quickstart
- Repository: https://github.com/aws-quickstart/quickstart-trend-micro-cloudone-helm-resource-provider
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-10T13:09:55+00:00

## Project purpose

An AWS CloudFormation resource type that deploys Trend Micro Cloud One Container Security into EKS clusters using helm.

## Why this project is used

AWS Quick Start Team

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws-cloudformation/cloudformation-cli-go-plugin, github.com/aws-quickstart/quickstart-helm-resource-provider, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go, github.com/stretchr/testify
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cmd/main.go, vpc/main.go, cmd/resource/action.go, cmd/resource/model.go

## Setup and usage

- Usage: Properties and return values for the resource type are documented here.
- Usage: Documentation for the helm chart and it's values are available here.

## Limitations and caveats

- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: AWSTemplateFormatVersion: "2010-09-09"
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: Type: "TrendMicro::CloudOneContainer::Helm"
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: ClusterID: my-cluster-name
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: Name: trendmicro-cloudone
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: Namespace: trendmicro-cloudone
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: cloudOne.admissionController.apiKey: {{resolve:secretsmanager:cloudone-api:SecretString:api-key}}
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: cloudOne.runtimeSecurity.apiKey: {{resolve:secretsmanager:cloudone-api:SecretString:api-key}}
- Deploy Trend Micro Cloud One Container Security fetching credentials stored in AWS Secrets Manager: cloudOne.runtimeSecurity.secret: {{resolve:secretsmanager:cloudone-api:SecretString:api-secret}}

## Evidence and provenance

- README: https://github.com/aws-quickstart/quickstart-trend-micro-cloudone-helm-resource-provider/blob/main/README.md
- README SHA: 416c59be99c67477edda6f8a8492a59de3dc4477
- Manifests: Dockerfile, go.mod, Makefile
- Sampled source files: cmd/main.go, vpc/main.go, cmd/resource/action.go, cmd/resource/model.go
- Git tree state: captured
- Evidence fingerprint: f9d6d0c0c5a1dd45976c9a82b28c572e26a3d7fd2293111d49a534630dc723b0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
