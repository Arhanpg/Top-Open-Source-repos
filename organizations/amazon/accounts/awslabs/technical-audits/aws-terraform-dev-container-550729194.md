# awslabs/aws-terraform-dev-container

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-terraform-dev-container
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T00:09:48+00:00

## Project purpose

A Visual Studio Code dev container that gives you a pre-configured environment for developing, testing, and deploying Terraform infrastructure as code across AWS, Microsoft Azure, and Google Cloud Platform (GCP).

## Why this project is used

A VSCode Dev Container with tools to help you build and manage AWS infrastructure with Terraform

## Core features

- Multi-cloud command line tooling: AWS CLI v2, Azure CLI, and Google Cloud SDK.: Multi-cloud command line tooling: AWS CLI v2, Azure CLI, and Google Cloud SDK.
  - Evidence: README.md#Features
- Terraform and supporting tools: terraform, terraform-docs, tflint (with AWS, Azure, and GCP rulesets), tfsec, terrascan, terragrunt, Terratest, infracost, check: Terraform and supporting tools: terraform, terraform-docs, tflint (with AWS, Azure, and GCP rulesets), tfsec, terrascan, terragrunt, Terratest, infracost, checkov, and pre-commit.
  - Evidence: README.md#Features
- VS Code integration: pre-installed extensions, editor settings, and tasks for common Terraform and authentication workflows.: VS Code integration: pre-installed extensions, editor settings, and tasks for common Terraform and authentication workflows.
  - Evidence: README.md#Features
- Pre-commit hooks for Terraform formatting, validation, documentation, security scanning, and secret detection.: Pre-commit hooks for Terraform formatting, validation, documentation, security scanning, and secret detection.
  - Evidence: README.md#Features
- Host credential mounts for AWS, Azure, GCP, and SSH, so credentials stay on the host.: Host credential mounts for AWS, Azure, GCP, and SSH, so credentials stay on the host.
  - Evidence: README.md#Features
- A persistent Terraform plugin cache to speed up repeated terraform init runs.: A persistent Terraform plugin cache to speed up repeated terraform init runs.
  - Evidence: README.md#Features

## Technology stack

- Languages: Shell, Dockerfile, HCL, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Docker build configuration
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .devcontainer/library-scripts/cloud-cli-tools.sh, .devcontainer/library-scripts/common-utils.sh, .devcontainer/library-scripts/terraform-tools.sh, .devcontainer/post-start.sh

## Setup and usage

- Installation: You can use the dev container in two ways: open this repository directly, or add the container to an existing Terraform project.
- Getting started: 1. Open the project folder in VS Code:
- Getting started: code aws-terraform-dev-container
- Getting started: 2. When VS Code prompts you, select **Reopen in Container**. You can also open the command palette (F1) and run **Dev Containers: Reopen in Container**.
- Getting started: 3. Wait for the container to build. The first build downloads the base image and installs the tools, which can take several minutes.
- Getting started: 4. When the container starts, the post-start command clears the terminal and prints the installed tool versions, the working directory, and authentication hints.
- Getting started: Once the container is running, authenticate to a cloud provider and initialize Terraform:
- Getting started: .devcontainer/scripts/aws-auth.sh

## Limitations and caveats

- Security considerations: - Credentials are mounted from the host rather than stored in the image.
- Security considerations: - Binary downloads in the build are verified against published SHA256 checksums (see .devcontainer/library-scripts/terraform-tools.sh).
- Security considerations: - The base image is pinned to a specific minor version rather than a floating tag, and third-party GitHub Actions used in continuous integration (CI) are pinned to commit SHAs.
- Security considerations: - Cloud-provider CLIs (Azure CLI, Google Cloud SDK) are installed from their vendors' official apt repositories with signed-by= keyrings.
- Security considerations: - Pre-commit hooks run security scanning and secret detection before code is committed.
- Security: See Security for how to report a vulnerability.

## Evidence and provenance

- README: https://github.com/awslabs/aws-terraform-dev-container/blob/main/README.md
- README SHA: 3120caba7617ab0d6de13bcea9149f6836793954
- Manifests: Makefile, .devcontainer/Dockerfile
- Sampled source files: .devcontainer/library-scripts/cloud-cli-tools.sh, .devcontainer/library-scripts/common-utils.sh, .devcontainer/library-scripts/terraform-tools.sh, .devcontainer/post-start.sh
- Git tree state: captured
- Evidence fingerprint: aa98d6a21a4875b0288da4c393df1866bb18f56121a99360a9eec974c3ac80ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
