# aws-samples/aws-multi-region-cicd-with-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-multi-region-cicd-with-terraform](https://github.com/aws-samples/aws-multi-region-cicd-with-terraform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-multi-region-cicd-with-terraform/blob/main/README.md)
- README blob SHA: e06d61419dd79dcbeb382c9eb5667849595b5d8e
- README bytes captured: 31642
- README truncated at capture limit: False
- Repository ID: 491255212
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A multi region CI/CD pipeline with AWS CodePipeline and AWS CodeBuild in Terraform

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T10:46:02+00:00

### Short excerpt (up to 300 words)

> Go to AWS CodeCommit This is what we To follow this sample See CONTRIBUTING for more

### README headings

- aws-multi-region-cicd-with-terraform
- Table of contents
- Overall Architecture
- Instructions to deploy the CI/CD pipeline
- Step 1: Prerequisites
- Terraform Remote State Management
- You can use below one liner
- For details, see [this](https://aws.amazon.com/premiumsupport/knowledge-center/iam-assume-role-cli/
- Update 111122223333 below to your central tooling account number
- Verify you assumed the role
- CI/CD
- Step 2: Deploy CI/CD pipeline resources in the central tooling account
- You can use below one liner
- For details, see [this](https://aws.amazon.com/premiumsupport/knowledge-center/iam-assume-role-cli/
- Update 111122223333 below to your central tooling account number
- Verify you assumed the role
- Ex: ./scripts/run-tf-prod-global.sh -b unique-namespace-for-tf-state-created-in-prereqs
- check the plan and then run:
- Ex: ./scripts/run-tf-prod.sh -b unique-namespace-for-tf-state-created-in-prereqs
- check the plan and then run:
- Sample infra workload
- Prerequisite
- Step 3: Push the infra repo code into AWS CodeCommit in the central tooling account
- You can use below one liner
- For details, see [this](https://aws.amazon.com/premiumsupport/knowledge-center/iam-assume-role-cli/
- Update 111122223333 below to your central tooling account number
- Verify you assumed the role
- Ex: git push codecommit feature-123:main # if you named your remote repo other than "codecommit", ensure to use the same name here
- Kick off a pipeline to deploy to a target workload account and a target region
- You can use below one liner

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Ex: git push codecommit feature-123:main # if you named your remote repo other than "codecommit", ensure to use the same name here

> Go to AWS CodeCommit

### Architecture and design: Overall Architecture

> This is what we

### Technology and requirements: Step 1: Prerequisites

> To follow this sample

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 31,706 |
| Shell | 23,120 |
| Smarty | 5,350 |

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
- Stars at capture: 62
- Forks at capture: 49
- Last updated: 2026-09-28T13:18:41Z
- Last pushed: 2023-07-27T23:15:19Z
- Topics: aws, cicd, multi-region, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-multi-region-cicd-with-terraform)
- [README](https://github.com/aws-samples/aws-multi-region-cicd-with-terraform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-multi-region-cicd-with-terraform/issues)
- [Releases](https://github.com/aws-samples/aws-multi-region-cicd-with-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
