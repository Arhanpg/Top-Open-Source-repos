# awslabs/amazon-ecr-credential-helper

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ecr-credential-helper
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-08T07:58:16+00:00

## Project purpose

The Amazon ECR Docker Credential Helper is a credential helper for the Docker daemon that makes it easier to use Amazon Elastic Container Registry.

## Why this project is used

Automatically gets credentials for Amazon ECR on docker push/docker pull

## Core features

- Your experience with the feature: Your experience with the feature
  - Evidence: README.md#Experimental features
- Issues or problems: Issues or problems
  - Evidence: README.md#Experimental features
- Suggested improvements: Suggested improvements
  - Evidence: README.md#Experimental features

## Technology stack

- Languages: Go, Shell, Makefile, Dockerfile, Go Template
- Frameworks/libraries: Unknown / not established
- Dependency names: github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/v4a, github.com/aws/aws-sdk-go-v2/service/ecr, github.com/aws/aws-sdk-go-v2/service/ecrpublic, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/signin, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/docker/docker-credential-helpers, github.com/mitchellh/go-homedir, github.com/sirupsen/logrus, github.com/stretchr/testify, go.yaml.in/yaml/v3, golang.org/x/sys
- Build/package tools: Docker build configuration, Go module manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ecr-login/cli/docker-credential-ecr-login/main.go, ecr-login/api/client.go, ecr-login/api/client_test.go, ecr-login/api/factory.go

## Setup and usage

- Usage: docker pull 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-repository:my-tag
- Usage: docker push 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-repository:my-tag
- Usage: docker pull public.ecr.aws/amazonlinux/amazonlinux:latest
- Usage: If you have configured additional profiles for use with the AWS CLI, you can use
- Usage: those profiles by specifying the AWS_PROFILE environment variable when invoking docker.
- Usage: AWS_PROFILE=myprofile docker pull 123456789012.dkr.ecr.us-west-2.amazonaws.com/my-repository:my-tag
- Usage: There is no need to use docker login or docker logout.

## Limitations and caveats

- Security disclosures: If you think you’ve found a potential security issue, please do not post it in the Issues. Instead, please follow the instructions here or email AWS security directly.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ecr-credential-helper/blob/main/README.md
- README SHA: 51bbb1064e1a01195ddef01ab794cd07bf087981
- Manifests: Dockerfile, Makefile, ecr-login/go.mod, ecr-login/vendor/github.com/aws/smithy-go/Makefile
- Sampled source files: ecr-login/cli/docker-credential-ecr-login/main.go, ecr-login/api/client.go, ecr-login/api/client_test.go, ecr-login/api/factory.go
- Git tree state: captured
- Evidence fingerprint: bf2e074065d9452ff5c4536162fc6640c3da9fa40e47bdc2d2c0128af6c2e0aa

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
