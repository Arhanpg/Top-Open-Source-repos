# aws-ia/terraform-aws-sce-tf-community

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-sce-tf-community
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T07:49:23+00:00

## Project purpose

The AWS Service Catalog Terraform Community Engine (TCE) provides an example for you to configure and install a Terraform engine in your AWS Service Catalog administrator account. The TCE deploys the core components needed to support Terraform Community Edition as an EXTERNAL AWS Service Catalog provisioning engine. With the engine installed into your account, you can use AWS Service Catalog as a single tool to organize, govern, and distribute your Terraform configurations within AWS. For more information about Terraform and AWS Service Catalog, see Getting started with Terraform.

## Why this project is used

The AWS Service Catalog Terraform Community Engine (TCE) provides an example for you to configure and install a Terraform engine in your AWS Service Catalog administrator account. The TCE deploys the core components needed to support Terraform Community Edition as an EXTERNAL AWS Service Catalog provisioning engine. With the engine installed into your account, you can use AWS Service Catalog as a single tool to organize, govern, and distribute your Terraform configurations within AWS. For more information about Terraform and AWS Service Catalog, see Getting started with Terraform.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Go, Shell, Dockerfile, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3
- Build/package tools: Docker build configuration, Python project manifest
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/golang/terraform-parameter-parser/main.go, src/python/sce-terraform-community-layer/python/sce_terraform_community/core/cli.py, src/python/terraform-runner/terraform_runner/__main__.py, src/golang/terraform-parameter-parser/archive_unzipper.go

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-sce-tf-community/blob/main/README.md
- README SHA: a264d26c47286a06b896630aa217681236e07b32
- Manifests: Makefile, .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile, src/python/pyproject.toml, src/python/terraform-runner/setup.py
- Sampled source files: src/golang/terraform-parameter-parser/main.go, src/python/sce-terraform-community-layer/python/sce_terraform_community/core/cli.py, src/python/terraform-runner/terraform_runner/__main__.py, src/golang/terraform-parameter-parser/archive_unzipper.go
- Git tree state: captured
- Evidence fingerprint: 61df9ec34d4e68b862376e214b4d458f96f1412e61f72a65befb71a6eae83596

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
