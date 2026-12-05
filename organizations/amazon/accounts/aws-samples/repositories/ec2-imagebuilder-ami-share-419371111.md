# aws-samples/ec2-imagebuilder-ami-share

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ec2-imagebuilder-ami-share](https://github.com/aws-samples/ec2-imagebuilder-ami-share)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ec2-imagebuilder-ami-share/blob/main/README.md)
- README blob SHA: 3f67ca6889b0a36ba4a4174b95bbc84ce9072e6c
- README bytes captured: 16247
- README truncated at capture limit: False
- Repository ID: 419371111
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CloudFormation template and CDK stack that contains a CustomResource with Lambda function to allow the setting of the targetAccountIds attribute of the EC2 Image Builder AMI distribution settings which is not currently supported (as of October 2021) in CloudFormation or CDK. 

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:10:11+00:00

### Short excerpt (up to 300 words)

> python3 -m venv .venv The solution architecture discussed See CONTRIBUTING for more

### README headings

- ec2-imagebuilder-ami-share
- Solution architecture
- Deploying the CloudFormation project
- Clean up the CloudFormation project
- Deploying the CDK project
- navigate to project directory
- install and activate a Python Virtual Environment
- install dependant libraries
- bootstrap the account to permit CDK deployments
- Clean up the CDK project
- Executing unit tests
- Executing static code analysis tool
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: install and activate a Python Virtual Environment

> python3 -m venv .venv

### Architecture and design: Solution architecture

> The solution architecture discussed

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 42,180 |
| Shell | 2,455 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: GitPython, attrs, aws-cdk.assets, aws-cdk.aws-applicationautoscaling, aws-cdk.aws-autoscaling-common, aws-cdk.aws-cloudformation, aws-cdk.aws-cloudwatch, aws-cdk.aws-codeguruprofiler, aws-cdk.aws-codestarnotifications, aws-cdk.aws-ec2, aws-cdk.aws-ecr, aws-cdk.aws-ecr-assets, aws-cdk.aws-efs, aws-cdk.aws-events, aws-cdk.aws-iam, aws-cdk.aws-imagebuilder, aws-cdk.aws-kms, aws-cdk.aws-lambda, aws-cdk.aws-logs, aws-cdk.aws-s3
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 2
- Last updated: 2026-02-04T22:50:59Z
- Last pushed: 2024-03-18T09:23:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ec2-imagebuilder-ami-share)
- [README](https://github.com/aws-samples/ec2-imagebuilder-ami-share/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ec2-imagebuilder-ami-share/issues)
- [Releases](https://github.com/aws-samples/ec2-imagebuilder-ami-share/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
