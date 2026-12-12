# aws-ia/terraform-aws-iam-identity-center

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-iam-identity-center
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-12T17:24:10+00:00

## Project purpose

hcl sso_groups = { Admin : { group_name = "Admin" group_description = "Admin IAM Identity Center Group" }, }

## Why this project is used

hcl sso_groups = { Admin : { group_name = "Admin" group_description = "Admin IAM Identity Center Group" }, }

## Core features

- Dynamic User Creation: Dynamic User Creation
  - Evidence: README.md#Features
- Dynamic Group Creation: Dynamic Group Creation
  - Evidence: README.md#Features
- Dynamic Group Membership Creation: Dynamic Group Membership Creation
  - Evidence: README.md#Features
- Dynamic Permission Set Creation: Dynamic Permission Set Creation
  - Evidence: README.md#Features
- Dynamic Account Assignment Creation: Dynamic Account Assignment Creation
  - Evidence: README.md#Features
- Dynamic Reference of Existing Users: Dynamic Reference of Existing Users
  - Evidence: README.md#Features
- Dynamic Reference of Existing Groups: Dynamic Reference of Existing Groups
  - Evidence: README.md#Features
- AWS Managed Policy Support: AWS Managed Policy Support
  - Evidence: README.md#Features
- Customer Managed Policy Support: Customer Managed Policy Support
  - Evidence: README.md#Features
- Dynamic Application Creation (with Portal Options, Users and Groups assignments and Assignments Access Scopes configuration): Dynamic Application Creation (with Portal Options, Users and Groups assignments and Assignments Access Scopes configuration)
  - Evidence: README.md#Features

## Technology stack

- Languages: HCL, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Basic Usage - Create Users and Groups with AWS Managed Policies: // This is a template file for a basic deployment.
- Basic Usage - Create Users and Groups with AWS Managed Policies: // Modify the parameters below with actual values
- Basic Usage - Create Users and Groups with AWS Managed Policies: module "aws-iam-identity-center" {
- Basic Usage - Create Users and Groups with AWS Managed Policies: source = "aws-ia/iam-identity-center/aws"
- Basic Usage - Create Users and Groups with AWS Managed Policies: // Create desired GROUPS in IAM Identity Center
- Basic Usage - Create Users and Groups with AWS Managed Policies: group_description = "Admin IAM Identity Center Group"
- Basic Usage - Create Users and Groups with AWS Managed Policies: group_description = "Dev IAM Identity Center Group"
- Basic Usage - Create Users and Groups with AWS Managed Policies: group_description = "QA IAM Identity Center Group"

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-iam-identity-center/blob/main/README.md
- README SHA: 12ff1ef96100c54b16d51de19ff55e31377659a9
- Manifests: .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 35764386f6515af162055af2882ade209a7be3a3d8a77cc956a380a74a31e72b

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
