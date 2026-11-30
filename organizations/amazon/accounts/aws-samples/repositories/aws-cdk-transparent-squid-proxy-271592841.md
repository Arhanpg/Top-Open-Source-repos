# aws-samples/aws-cdk-transparent-squid-proxy

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-cdk-transparent-squid-proxy](https://github.com/aws-samples/aws-cdk-transparent-squid-proxy)
- Default branch: master
- README: [Open upstream README](https://github.com/aws-samples/aws-cdk-transparent-squid-proxy/blob/master/README.md)
- README blob SHA: 4cecd0f58b561b910fc66fbc4e008f3ee0934858
- README bytes captured: 21584
- README truncated at capture limit: False
- Repository ID: 271592841
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Repo to build a transparent egress proxy (DNS Filtering) in AWS using the AWS Cloud Development Kit (CDK)

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-11-30T14:44:44+00:00

### Short excerpt (up to 300 words)

> $ pip install -r In summary, the CDK $ pip install -r

### README headings

- AWS CDK Python project to deploy DNS filtering with Squid
- Architecture
- Addressing availability
- CDK Recap
- **Context**
- **CDK Squid app**
- Get context variable values
- **VPC stack**
- **Squid stack**
- Add policy to allow EC2 update instance attributes
- Replace parameters with values in the user data
- Add User data to Launch Config of the autoscaling group
- Loop through all non public subnets in AZ to identify route table and create a tag value string
- Tag the ASG with route table ids
- Create IAM role for Lambda
- Add policies to allow Lambda that allow it to update route tables of the VPC to point to a healthy Squid instance ENI
- **Test Instance stack**
- Deploying the solution
- 1: Clone the Git repository
- 2: Prepare context variables
- 3. Create and activate the virtual environment
- Windows Command Prompt
- Windows PowerShell
- 4. Install dependencies
- 5. Synthesize the templates
- 6. Bootstrap the environment
- 7. Deploy the solution
- Testing the solution
- Cleaning up
- Resources

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: 4. Install dependencies

> $ pip install -r

### Architecture and design: Architecture

> In summary, the CDK

### Technology and requirements: 4. Install dependencies

> $ pip install -r

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 21,852 |
| Shell | 3,225 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured)
- setup.py (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 9
- Forks at capture: 6
- Last updated: 2026-01-22T02:11:12Z
- Last pushed: 2021-08-04T17:05:32Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-cdk-transparent-squid-proxy)
- [README](https://github.com/aws-samples/aws-cdk-transparent-squid-proxy/blob/master/README.md)
- [Issues](https://github.com/aws-samples/aws-cdk-transparent-squid-proxy/issues)
- [Releases](https://github.com/aws-samples/aws-cdk-transparent-squid-proxy/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
