# aws-samples/sample-automate-oracle-dataguard-switchover-and-failover

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-automate-oracle-dataguard-switchover-and-failover](https://github.com/aws-samples/sample-automate-oracle-dataguard-switchover-and-failover)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-automate-oracle-dataguard-switchover-and-failover/blob/main/README.md)
- README blob SHA: bd249fef3d7d3746deac3a9764f6872c40c6070a
- README bytes captured: 31900
- README truncated at capture limit: False
- Repository ID: 1272143474
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:01:35+00:00

### Short excerpt (up to 300 words)

> sudo yum install -y This solution deploys a python3 -m venv .venv Before adopting this solution,

### README headings

- Oracle Data Guard Automation
- Constraints and Limitations
- Architecture
- Prerequisites
- Development Machine
- Oracle EC2 Instances (Primary and Standby)
- SSM Agent
- Oracle Database
- Deployment
- First-Time Setup
- Clone the repo
- Create virtual environment and install dependencies
- Bootstrap CDK (first time only, per account/region)
- Synthesize CloudFormation template (validates without deploying)
- Deploy
- Returning to an Existing Clone
- Activate the existing virtual environment
- Ensure your AWS credentials are loaded for the correct account
- Or use a named profile:
- Now you can run CDK commands
- Post-Deployment Setup
- 1. Populate Secrets Manager
- 2. Subscribe to SNS Notifications
- 3. Verify Deployment
- Verify Lambdas exist
- Verify Step Functions state machines
- Verify DynamoDB table
- Verify SNS topic
- Test SSM connectivity to Oracle instances
- 4. Verify DG Configuration is Healthy

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Install if missing (Amazon Linux 2 / RHEL)

> sudo yum install -y

### Architecture and design: Architecture

> This solution deploys a

### Technology and requirements: Create virtual environment and install dependencies

> python3 -m venv .venv

### Limitations and security: Constraints and Limitations

> Before adopting this solution,

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 96,494 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-06-17T11:14:30Z
- Last pushed: 2026-06-17T11:14:25Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-automate-oracle-dataguard-switchover-and-failover)
- [README](https://github.com/aws-samples/sample-automate-oracle-dataguard-switchover-and-failover/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-automate-oracle-dataguard-switchover-and-failover/issues)
- [Releases](https://github.com/aws-samples/sample-automate-oracle-dataguard-switchover-and-failover/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
