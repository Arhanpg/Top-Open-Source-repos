# aws-ia/terraform-aws-serverless-streamlit-app

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-serverless-streamlit-app
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T07:58:11+00:00

## Project purpose

In v2, the custom_header_name and custom_header_value variables no longer have static default values. To improve security posture, the previous defaults are no longer accepted.

## Why this project is used

In v2, the custom_header_name and custom_header_value variables no longer have static default values. To improve security posture, the previous defaults are no longer accepted.

## Core features

- Serverless deployment using ECS, Application Load Balancer, and CloudFront: Serverless deployment using ECS, Application Load Balancer, and CloudFront
  - Evidence: README.md#Features
- Ability to reference existing VPCs, Subnets, Security Groups, and IAM Roles/Policies: Ability to reference existing VPCs, Subnets, Security Groups, and IAM Roles/Policies
  - Evidence: README.md#Features
- Automated build of Docker Images: Automated build of Docker Images
  - Evidence: README.md#Features
- Automated push of Docker Images to Amazon Elastic Container Registry (ECR): Automated push of Docker Images to Amazon Elastic Container Registry (ECR)
  - Evidence: README.md#Features
- Configurable automated CloudFront Invalidations: Configurable automated CloudFront Invalidations
  - Evidence: README.md#Features
- Dynamic rollback to previous app versions via image tag: Dynamic rollback to previous app versions via image tag
  - Evidence: README.md#Features

## Technology stack

- Languages: HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, langchain, streamlit
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-serverless-streamlit-app/blob/main/README.md
- README SHA: 4ae35c3056071ba6411c6cd318fc8b666566819b
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile, examples/basic/app/Dockerfile, examples/basic/app/requirements.txt, examples/existing-resources/app/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: e6d0be40efbf207bb74a16e7d562a581ebe6b3c35817ae5cbe92f4434b9fb767

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
