# aws-samples/aws-sample-infra-resources-terraform

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-sample-infra-resources-terraform](https://github.com/aws-samples/aws-sample-infra-resources-terraform)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-sample-infra-resources-terraform/blob/main/README.md)
- README blob SHA: fc45372335f33c48d3e080619b14d3fa66419080
- README bytes captured: 6045
- README truncated at capture limit: False
- Repository ID: 491692804
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

A sample infra resources code in Terraform that goes into a target workload account. This code is pushed into the AWS CodeCommit repo for our sample.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T12:21:26+00:00

### Short excerpt (up to 300 words)

> Set up the central See CONTRIBUTING for more

### README headings

- aws-sample-infra-resources-terraform
- Table of contents
- Sample Workload Infra
- Prerequisites:
- To push the infra repo code into AWS CodeCommit in the central tooling account:
- To deploy resources into the target workload accounts:
- To destroy the resources in the target workload accounts:
- You can use below one liner
- For details, see [this](https://aws.amazon.com/premiumsupport/knowledge-center/iam-assume-role-cli/
- Verify you assumed the role
- Ex: ./scripts/run-tf-regional-destroy.sh -t dev_us-east-1/research/1.0 -g eu-central-1 -r eu-central-1 -b org-awesome-tf-state
- Ex: ./scripts/run-tf-global-destroy.sh -t dev_global/research/1.0 -g eu-central-1 -r eu-central-1 -b org-awesome-tf-state
- Security
- License
- Requirements
- Providers
- Modules
- Resources
- Inputs
- Outputs

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Prerequisites:

> Set up the central

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 7,012 |
| Shell | 5,999 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- No recognised manifests found or captured

- Manifest scan truncated by GitHub: False
- Manifest capture state: none_found

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 5
- Last updated: 2026-01-22T00:57:13Z
- Last pushed: 2022-05-22T20:09:31Z
- Topics: aws, multi-region, terraform

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-sample-infra-resources-terraform)
- [README](https://github.com/aws-samples/aws-sample-infra-resources-terraform/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-sample-infra-resources-terraform/issues)
- [Releases](https://github.com/aws-samples/aws-sample-infra-resources-terraform/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
