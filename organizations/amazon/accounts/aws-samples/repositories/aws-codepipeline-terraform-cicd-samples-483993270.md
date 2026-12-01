# aws-samples/aws-codepipeline-terraform-cicd-samples

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-codepipeline-terraform-cicd-samples](https://github.com/aws-samples/aws-codepipeline-terraform-cicd-samples)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-codepipeline-terraform-cicd-samples/blob/main/README.md)
- README blob SHA: 336aa203b88700d0bcfc84606b6abf9b9ae9d368
- README bytes captured: 14178
- README truncated at capture limit: False
- Repository ID: 483993270
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T05:35:18+00:00

### Short excerpt (up to 300 words)

> If you are planning The artifact bucket is

### README headings

- AWS CodePipeline CI/CD example
- Directory Structure
- Installation
- Step 1: Clone this repository.
- Step 2: Update the variables in `examples/terraform.tfvars` based on your requirement. Make sure you are updating the variables project_name, environment, source_repo_name, source_repo_branch, create_new_repo, stage_input and build_projects.
- Step 3: Update remote backend configuration as required
- Step 4: Configure the AWS Command Line Interface (AWS CLI) where this IaC is being executed. For more information, see [Configuring the AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html).
- Step 5: Initialize the directory. Run terraform init
- Step 6: Start a Terraform run using the command terraform apply
- Pre-Requisites
- Step 1: You would get source_repo_clone_url_http as an output of the installation step. Clone the repository to your local.
- Step 2: Clone this repository.
- Step 3: Copy the templates folder to the AWS CodeCommit sourcecode repository which contains the terraform code to be deployed.
- Step 4: Update the variables in the template files with appropriate values and push the same.
- Step 5: Trigger the pipeline created in the Installation step.
- Tool versions
- Suppressing findings
- trivy:ignore:AVD-AWS-0089
- Pipeline stages and run order
- Known limitations
- Requirements
- Providers
- Modules
- Resources
- Inputs
- Outputs
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step 2: Update the variables in `examples/terraform.tfvars` based on your requirement. Make sure you are updating the variables project_name, environment, source_repo_name, source_repo_branch, create_new_repo, stage_input and build_projects.

> If you are planning

### Limitations and security: Known limitations

> The artifact bucket is

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 41,287 |
| Shell | 2,438 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 121
- Forks at capture: 120
- Last updated: 2026-10-02T09:23:07Z
- Last pushed: 2026-11-16T18:22:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-codepipeline-terraform-cicd-samples)
- [README](https://github.com/aws-samples/aws-codepipeline-terraform-cicd-samples/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-codepipeline-terraform-cicd-samples/issues)
- [Releases](https://github.com/aws-samples/aws-codepipeline-terraform-cicd-samples/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
