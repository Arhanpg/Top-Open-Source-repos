# aws-ia/terraform-aws-runtask-iam-access-analyzer

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-runtask-iam-access-analyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-15T09:24:11+00:00

## Project purpose

Use this module to integrate HCP Terraform Run Tasks with AWS IAM Access Analyzer for policy validation.

## Why this project is used

Use this module to integrate HCP Terraform Run Tasks with AWS IAM Access Analyzer for policy validation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Shell, Smarty, Makefile, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Usage: * Build and package the Lambda files
- Usage: * Refer to the module\_workspace for steps to deploy this module in HCP Terraform.
- Usage: * After you deployed the module\_workspace, navigate to your HCP Terraform organization, go to Organization Settings > Integrations > Run tasks to find the newly created Run Task.
- Usage: * You can use this run task in any workspace where you have standard IAM resource policy document. Refer to the demo\_workspace for more details.

## Limitations and caveats

- Limitations: 1. Does not provide verbose error / warning messages in Run Task console. In the future, we will explore possibility to provide verbose logging.
- Limitations: 2. Does not support Terraform computed resources.
- Limitations: For example, the tool will report no IAM policy found for the following Terraform template. The policy json string is a computed resource. The plan output doesn't contain information of IAM policy document.
- Limitations: resource "aws_s3_bucket" "b" {
- Limitations: bucket = "my-tf-test-bucket"
- Limitations: resource "aws_iam_policy" "policy" {
- Limitations: description = "A test policy"
- Limitations: policy = jsonencode({

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-runtask-iam-access-analyzer/blob/main/README.md
- README SHA: 6099d30696145c42fb83328f2bd79f0e9a815ff5
- Manifests: Makefile, .project_automation/functional_tests/Dockerfile, .project_automation/publication/Dockerfile, .project_automation/static_tests/Dockerfile, lambda/runtask_callback/Makefile, lambda/runtask_callback/requirements.txt
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 689f9a1f8bcdc890ca7c3ceab953c8b05896902ee0ce6756ac76b206c11b25e6

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
