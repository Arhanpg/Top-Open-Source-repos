# aws-samples/ec2-imagebuilder-vmdk-export

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ec2-imagebuilder-vmdk-export](https://github.com/aws-samples/ec2-imagebuilder-vmdk-export)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ec2-imagebuilder-vmdk-export/blob/main/README.md)
- README blob SHA: df6f42c504b4d2514fa53038cfb6443042d841fa
- README bytes captured: 17300
- README truncated at capture limit: False
- Repository ID: 463814082
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

CDK stack that contains an event-driven approach to AMI creation, distribution and sharing as well as the exporting of the AMI to vmdk format. The project contains a CustomResource Lambda which allows the setting of the targetAccountIds attribute of the EC2 Image Builder AMI distribution settings which is not currently supported in CloudFormation.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:11:00+00:00

### Short excerpt (up to 300 words)

> python3 -m venv .venv The solution architecture discussed See CONTRIBUTING for more

### README headings

- ec2-imagebuilder-vmdk-export
- Solution architecture
- Deploying the project
- navigate to project directory
- install and activate a Python Virtual Environment
- install dependant libraries
- bootstrap the account to permit CDK deployments
- Executing the project
- Clean up the project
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
| Python | 82,158 |
| Shell | 3,987 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: GitPython, Jinja2, MarkupSafe, attrs, autopep8, aws-cdk.assets, aws-cdk.aws-apigateway, aws-cdk.aws-applicationautoscaling, aws-cdk.aws-autoscaling, aws-cdk.aws-autoscaling-common, aws-cdk.aws-autoscaling-hooktargets, aws-cdk.aws-certificatemanager, aws-cdk.aws-cloudformation, aws-cdk.aws-cloudfront, aws-cdk.aws-cloudwatch, aws-cdk.aws-codebuild, aws-cdk.aws-codecommit, aws-cdk.aws-codeguruprofiler, aws-cdk.aws-codestarnotifications, aws-cdk.aws-cognito
- setup.py (capture: captured)
- stacks/vmdkexport/resources/vmexport/publishvmdkmetadata/requirements.txt (capture: captured) — dependency clues: Jinja2, MarkupSafe

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 5
- Forks at capture: 1
- Last updated: 2025-11-18T23:57:00Z
- Last pushed: 2024-09-04T00:14:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ec2-imagebuilder-vmdk-export)
- [README](https://github.com/aws-samples/ec2-imagebuilder-vmdk-export/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ec2-imagebuilder-vmdk-export/issues)
- [Releases](https://github.com/aws-samples/ec2-imagebuilder-vmdk-export/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
