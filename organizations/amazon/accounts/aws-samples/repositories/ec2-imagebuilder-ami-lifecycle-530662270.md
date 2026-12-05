# aws-samples/ec2-imagebuilder-ami-lifecycle

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/ec2-imagebuilder-ami-lifecycle](https://github.com/aws-samples/ec2-imagebuilder-ami-lifecycle)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/ec2-imagebuilder-ami-lifecycle/blob/main/README.md)
- README blob SHA: fa246efa49748394ef0e9aa1d3649fa4e915ec7f
- README bytes captured: 35499
- README truncated at capture limit: False
- Repository ID: 530662270
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T00:09:49+00:00

### Short excerpt (up to 300 words)

> The AMI Orchestrator provides python3 -m venv .env The solution architecture is pip install -r requirements.txt See CONTRIBUTING for more

### README headings

- ec2-imagebuilder-ami-lifecycle
- Solution architecture
- AMI Orchestrator overview
- AMI Lifecycle overview
- AMI Lifecycle Events
- API Endpoints and documentation
- AMI Selection
- AMI Semantic Versioning
- AMI Semantic Versioning for AMI Creation
- AMI Semantic Versioning for AMI Patch
- AMI Lifecycle State Machines
- AMI Build State Machine
- AMI Smoke Tests State Machine
- AMI Vulnerability Scans State Machine
- AMI QA Certification Request State Machine
- AMI Mark for Production State Machine
- AMI Patch State Machine
- AMI Tagging
- Deploying the project
- navigate to project directory
- install and activate a Python Virtual Environment
- install dependant libraries
- bootstrap the account to permit CDK deployments
- Verifying the deployment
- Testing the project
- Generate an AMI via the Orchestrator API CLI
- navigate to the CLI application
- create a virtual env
- activate the virtual env
- install pip dependencies

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: AMI Orchestrator overview

> The AMI Orchestrator provides

### Getting started and usage: install and activate a Python Virtual Environment

> python3 -m venv .env

### Architecture and design: Solution architecture

> The solution architecture is

### Technology and requirements: install pip dependencies

> pip install -r requirements.txt

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 926,076 |
| HTML | 20,941 |
| Shell | 13,413 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: ConfigArgParse, GitPython, Jinja2, Markdown, MarkupSafe, PyYAML, aiodns, aiohttp, aiomultiprocess, aiosignal, argcomplete, async-timeout, attrs, aws-cdk.assets, aws-cdk.aws-acmpca, aws-cdk.aws-apigateway, aws-cdk.aws-applicationautoscaling, aws-cdk.aws-autoscaling, aws-cdk.aws-autoscaling-common, aws-cdk.aws-autoscaling-hooktargets
- setup.py (capture: captured)
- client/requirements.txt (capture: captured) — dependency clues: boto3, botocore, jmespath, python-dateutil, s3transfer, semver, six, urllib3
- stacks/amilifecycle/resources/cli/requirements.txt (capture: captured) — dependency clues: GitPython, boto3, botocore, certifi, charset-normalizer, gitdb, idna, jmespath, python-dateutil, requests, s3transfer, simple-term-menu, six, smmap, urllib3
- stacks/amilifecycle/resources/lambda/ami_lifecycle/requirements.txt (capture: captured) — dependency clues: Jinja2, MarkupSafe, PyYAML, certifi, charset-normalizer, idna, requests, urllib3
- stacks/amilifecycle/resources/lambda/api_creator/requirements.txt (capture: captured) — dependency clues: PyYAML

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 0
- Last updated: 2026-02-04T22:50:56Z
- Last pushed: 2024-08-09T18:25:09Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/ec2-imagebuilder-ami-lifecycle)
- [README](https://github.com/aws-samples/ec2-imagebuilder-ami-lifecycle/blob/main/README.md)
- [Issues](https://github.com/aws-samples/ec2-imagebuilder-ami-lifecycle/issues)
- [Releases](https://github.com/aws-samples/ec2-imagebuilder-ami-lifecycle/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
