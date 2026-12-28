# aws-samples/amazon-ecr-repository-compliance-webhook

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-ecr-repository-compliance-webhook
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-28T10:15:52+00:00

## Project purpose

[sar-deploy]: https://img.shields.io/badge/Serverless%20Application%20Repository-Deploy%20Now-blue?style=flat-square [sar-logo]: https://img.shields.io/badge/Serverless%20Application%20Repository-View-blue?style=flat-square

## Why this project is used

A Kubernetes ValidatingWebhookConfiguration and serverless backend: Deny Pods with container images that don't meet your compliance requirements

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Go, Makefile, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go, github.com/aws/aws-xray-sdk-go, github.com/sirupsen/logrus, github.com/stretchr/objx, github.com/stretchr/testify, golang.org/x/sync, k8s.io/api, k8s.io/apimachinery
- Build/package tools: Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: main.go, pkg/function/container.go, pkg/function/ecr.go, pkg/function/middleware.go

## Setup and usage

- Usage: To use this SAR application:
- Usage: 1. Deploy the serverless application
- Usage: 2. Configure and deploy the ValidatingWebhookConfiguration resource into your Kubernetes cluster (EKS or otherwise). The cluster must have this plugin enabled and have support for the admissionregistration.k8s.io/v1beta1 API. See the official Kubernetes documentation here for details. Amazon Elastic Kubernetes Service has supported Dynamic Admissio

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-ecr-repository-compliance-webhook/blob/master/README.md
- README SHA: 8c172ce8e2780984caa384efc00e3ea23aef5919
- Manifests: go.mod, Makefile
- Sampled source files: main.go, pkg/function/container.go, pkg/function/ecr.go, pkg/function/middleware.go
- Git tree state: captured
- Evidence fingerprint: 76325bc6b54b5d61ed042e641747f17f06c62f7e6a18ac5ec7323ff11c55a20b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
