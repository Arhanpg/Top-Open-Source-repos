# awslabs/crossplane-on-eks

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/crossplane-on-eks
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T21:01:32+00:00

## Project purpose

> **Note**: AWS Blueprints for Crossplane on Amazon Elastic Kubernetes Service is under active development and should be considered a pre-production framework.

## Why this project is used

Crossplane bespoke composition blueprints for AWS resources

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, datetime, github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/aws/protocol/eventstream, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/checksum, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/internal/s3shared, github.com/aws/aws-sdk-go-v2/service/s3, github.com/aws/aws-sdk-go-v2/service/sqs, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/knadh/koanf, github.com/mitchellh/copystructure, github.com/mitchellh/mapstructure, github.com/mitchellh/reflectwalk, github.com/pkg/errors, golang.org/x/sys
- Build/package tools: Docker build configuration, Go module manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .github/scripts/e2e-delete-lbs.py, .github/scripts/e2e-delete-log-groups.py, .github/scripts/e2e-delete-sgs.py, bootstrap/terraform-fully-private/scripts/cleanup.sh

## Setup and usage

- Getting Started: ✅ Bootstrap EKS Cluster
- Getting Started: This repo provides multiple options to bootstrap Amazon EKS Clusters with Crossplane and AWS Providers.
- Getting Started: Checkout the following README for full deployment configuration
- Getting Started: - Bootstrap EKS Cluster with eksctl
- Getting Started: - Bootstrap EKS Cluster with Terraform
- Getting Started: ✅ Configure the EKS cluster
- Getting Started: Enable IRSA support for your EKS cluster for the necessary permissions to spin up other AWS services.
- Getting Started: Depending on the provider, refer to the bootstrap README for this configuration.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/crossplane-on-eks/blob/main/README.md
- README SHA: da056a922680777cd1297d51464304cb393dda6e
- Manifests: examples/upbound-aws-provider/composite-resources/serverless-examples/object-processor-app/Dockerfile, examples/upbound-aws-provider/composite-resources/serverless-examples/object-processor-app/go.mod, examples/upbound-aws-provider/composite-resources/serverless-examples/microservice/src/requirements.txt
- Sampled source files: .github/scripts/e2e-delete-lbs.py, .github/scripts/e2e-delete-log-groups.py, .github/scripts/e2e-delete-sgs.py, bootstrap/terraform-fully-private/scripts/cleanup.sh
- Git tree state: captured
- Evidence fingerprint: 7e3be22360e22dd677a4b6e81ce26130821cec5a6843f97e2ed3c63e27b6d4e0

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
