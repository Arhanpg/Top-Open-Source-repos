# aws-samples/sample-redshift-evr-tip

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-redshift-evr-tip](https://github.com/aws-samples/sample-redshift-evr-tip)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-redshift-evr-tip/blob/main/README.md)
- README blob SHA: 6ab02ebbfd4adcbd3485f0c1792174b8d9a00bad
- README bytes captured: 33584
- README truncated at capture limit: False
- Repository ID: 1217233225
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T11:10:23+00:00

### Short excerpt (up to 300 words)

> /Applications/Python\ 3.13/Install\ Certificates.command If The VPC has five pip install -r requirements.txt

### README headings

- Redshift + Enhanced VPC Routing + Identity Center
- Architecture
- Prerequisites
- Tools
- AWS Profile
- Warehouse account (Redshift, S3, CloudFormation)
- Management account (Identity Center operations)
- Python Dependencies
- Python SSL Certificate Trust Store (macOS)
- Replace 3.13 with your installed Python version
- Multi-Region KMS Key (required for us-east-2 deployment)
- Datalake Account Setup (required for S3 Access Grants)
- 1. S3 bucket for test data
- 2. S3AccessGrantsCarrierRole (IAM role in the datalake account)
- 3. S3 Access Grants instance — registered with Identity Center
- 4. Cross-account resource policy on the Access Grants instance
- 5. S3 Access Grants location
- 6. S3 Access Grant — granting access to the IdC user or group
- 7. DatalakeAccessApp — custom Identity Center application
- Create the application
- Add jwt-bearer grant with Okta TTI
- Add required scopes
- Allow warehouse account to call CreateTokenWithIAM
- Assign users who need access
- 8. DatalakeAccessRole
- Deployment
- Step 1: Deploy the VPC Stack
- Step 2: Deploy the Redshift Stack
- Step 3: Create the Redshift Clusters
- Post-Deployment: Assign Users to Identity Center Applications

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Replace 3.13 with your installed Python version

> /Applications/Python\ 3.13/Install\ Certificates.command If

### Architecture and design: Architecture

> The VPC has five

### Technology and requirements: Python Dependencies

> pip install -r requirements.txt

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 100,811 |
| Shell | 56,951 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, redshift_connector, rich

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-04-21T20:37:28Z
- Last pushed: 2026-04-21T17:54:38Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-redshift-evr-tip)
- [README](https://github.com/aws-samples/sample-redshift-evr-tip/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-redshift-evr-tip/issues)
- [Releases](https://github.com/aws-samples/sample-redshift-evr-tip/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
