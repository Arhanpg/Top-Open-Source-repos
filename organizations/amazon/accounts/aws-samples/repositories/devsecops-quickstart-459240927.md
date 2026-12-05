# aws-samples/devsecops-quickstart

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/devsecops-quickstart](https://github.com/aws-samples/devsecops-quickstart)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/devsecops-quickstart/blob/main/README.md)
- README blob SHA: 0763f3172b46acba1a418cd596a52b6bcc808e7e
- README bytes captured: 13331
- README truncated at capture limit: False
- Repository ID: 459240927
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Quickly set up a ready to use development environment integrated with a multi-account CI/CD pipeline following security and DevOps best practices

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-04T23:17:16+00:00

### Short excerpt (up to 300 words)

> This artefact helps development An AWS Account to See CONTRIBUTING for more

### README headings

- DevSecOps Quick Start
- Prerequisites
- Set UP the Project
- 1. Clone GitHub repository
- 2. Configure accounts and regions
- 3. Set up Python environment
- Bootstrap Account(s)
- 4. [Configure AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) to point to the account and region
- 5. Run CDK Bootstrap
- 6. [Configure AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) to point to the account and rgion
- 7. Run CDK Bootstrap
- Configure Snyk authentication token in toolchain account
- 8. [Configure AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) to point to the account and rgion
- Seed project's code to toolchain account
- 9. [Configure AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) to point to the account and region
- 10. Create CodeCommit repository
- 11. Setup Git Credential Helper for AWS CodeCommit
- 12. Seed CodeCommit repository
- Deploy CI/CD pipeline in toolchain account
- 13. [Configure AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/cli-chap-configure.html) to point to the account and region
- 14. Deploy
- Verify deployment in toolchain account
- AWS CodeCommit Repository
- AWS Cloud9 Environment
- AWS CodePipeline pipeline
- Verify deployment in target account(s)
- What Now?
- FAQ
- Q: How to access the Cloud9 Environment?
- Q: How to add a new deployment target to the pipeline?

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: DevSecOps Quick Start

> This artefact helps development

### Technology and requirements: Prerequisites

> An AWS Account to

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 29,729 |
| Python | 24,177 |
| Open Policy Agent | 4,443 |
| Shell | 709 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured)
- requirements.txt (capture: captured) — dependency clues: aws-cdk.aws-cloud9, aws-cdk.aws-codebuild, aws-cdk.aws-codecommit, aws-cdk.aws-codedeploy, aws-cdk.aws-codepipeline, aws-cdk.aws-codepipeline-actions, aws-cdk.aws-lambda, aws-cdk.aws-lambda-go, aws-cdk.aws-s3, aws-cdk.aws-s3-assets, aws-cdk.aws-s3-deployment, aws-cdk.aws_ssm, aws-cdk.core, aws-cdk.pipelines, black, boto3, botocore, flake8, urllib3
- setup.py (capture: captured)
- devsecops_quickstart/opa_scan/go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/service/codepipeline, github.com/aws/aws-sdk-go-v2/service/s3, github.com/open-policy-agent/opa

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 51
- Forks at capture: 14
- Last updated: 2026-01-28T07:46:51Z
- Last pushed: 2023-10-18T01:57:15Z
- Topics: aws, cdk, cdk-pipelines, cicd, devops, devsecops, secops

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/devsecops-quickstart)
- [README](https://github.com/aws-samples/devsecops-quickstart/blob/main/README.md)
- [Issues](https://github.com/aws-samples/devsecops-quickstart/issues)
- [Releases](https://github.com/aws-samples/devsecops-quickstart/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
