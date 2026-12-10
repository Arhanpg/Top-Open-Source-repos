# aws-samples/sample-pipeline-generator

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-pipeline-generator](https://github.com/aws-samples/sample-pipeline-generator)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-pipeline-generator/blob/main/README.md)
- README blob SHA: 2eb20b4e65c089b5838a90ba0373d94a988cbad1
- README bytes captured: 21024
- README truncated at capture limit: False
- Repository ID: 1356991621
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T10:15:26+00:00

### Short excerpt (up to 300 words)

> pip install pre-commit==4.0.1 check-jsonschema==0.30.0 The platform is two-layered: See TROUBLESHOOTING.md for the

### README headings

- sample-pipeline-generator
- Table of contents
- Architecture
- Repository layout
- Requirements
- Tooling
- AWS
- Install the local hooks
- Quickstart
- 1. Bootstrap the AWS account (once per account)
- 2. Configure environment variables for an example
- 3. Deploy the example pipeline
- 4. Run the pipeline
- Quality gates
- Extend and customize
- Destroy
- 1. Destroy each pipeline (ECR must be empty; set ecr_force_delete = true in inputs.tfvars for dev)
- 2. Destroy shared account-level resources (VPC, shared ECR)
- 3. The OpenTofu state bucket is not managed by the module — delete manually if the account is being decommissioned
- Documentation index
- Platform
- Examples
- Tests
- Agent guidance
- Known issues and troubleshooting
- Security
- Before production use
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install the local hooks

> pip install pre-commit==4.0.1 check-jsonschema==0.30.0

### Architecture and design: Architecture

> The platform is two-layered:

### Limitations and security: Known issues and troubleshooting

> See TROUBLESHOOTING.md for the

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 232,688 |
| Python | 49,609 |
| Makefile | 24,492 |
| Smarty | 4,448 |
| Dockerfile | 546 |
| Shell | 204 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-lambda-powertools, boto3, pytest, pytest-cov
- tests/requirements.txt (capture: captured) — dependency clues: boto3, pytest
- infra/deployments/Makefile (capture: captured)
- code/shared/copy-intermediate-to-output/Dockerfile (capture: captured)
- code/shared/copy-intermediate-to-output/pyproject.toml (capture: captured) — dependency clues: aws-lambda-powertools, boto3, moto, pytest, pytest-cov

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 7
- Forks at capture: 2
- Last updated: 2026-10-26T07:23:23Z
- Last pushed: 2026-11-03T00:06:10Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-pipeline-generator)
- [README](https://github.com/aws-samples/sample-pipeline-generator/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-pipeline-generator/issues)
- [Releases](https://github.com/aws-samples/sample-pipeline-generator/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
