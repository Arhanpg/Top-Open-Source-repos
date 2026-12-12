# aws-samples/vpc-cidr-management-api-sam

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/vpc-cidr-management-api-sam](https://github.com/aws-samples/vpc-cidr-management-api-sam)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/vpc-cidr-management-api-sam/blob/main/README.md)
- README blob SHA: 47174d2ceb50c925895b37a423db944da722a039
- README bytes captured: 4082
- README truncated at capture limit: False
- Repository ID: 416141748
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-12T02:07:56+00:00

### Short excerpt (up to 300 words)

> This API is used pip install -r cidr_management/requirements.txt The provisioning application is pip install -r cidr_management/requirements.txt

### README headings

- Centralized CIDR Management API deployed with SAM CLI
- Features of the API
- Product Versions
- Directory structure
- Architecture
- Local env setup and unit test
- Deployment
- Configure AWS named profile for the required {account,region} environment
- Install dependencies
- Sam Build
- For initial deployment, use the --guided flag, provided the requested params, and save config to samconfig.toml
- For subsequent deployments, use the params in samconfig.toml
- Integration Test
- Set the stack name used in the sam config
- Run integ tests. boto3 uses credentials in the aws default profile, make sure default profile is configured
- OpenAPI Spec
- Example Usage of the API
- Return all Available CIDRs of size=24, in region=us-west-2
- Return all Allocated CIDRs of size=24, in region=us-west-2
- Return all CIDRs of size=24, in region=us-west-2 which are locked, but not assigned
- Allocate and lock a CIDR of size=24, in region=us-west-2, in account=itx-999
- Assign locked CIDR when VPC provisioning succeeds
- Unlock locked CIDR  when VPC provisioning fails
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Features of the API

> This API is used

### Getting started and usage: Install dependencies

> pip install -r cidr_management/requirements.txt

### Architecture and design: Architecture

> The provisioning application is

### Technology and requirements: Install dependencies

> pip install -r cidr_management/requirements.txt

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 68,917 |
| Gherkin | 5,577 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cidr_management/requirements.txt (capture: captured) — dependency clues: attrs, behave, boto3, botocore, certifi, charset-normalizer, idna, iniconfig, jmespath, packaging, parse, pluggy, py, pyparsing, pytest, python-dateutil, requests, s3transfer, six, toml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2024-11-28T00:24:24Z
- Last pushed: 2026-01-22T18:23:19Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/vpc-cidr-management-api-sam)
- [README](https://github.com/aws-samples/vpc-cidr-management-api-sam/blob/main/README.md)
- [Issues](https://github.com/aws-samples/vpc-cidr-management-api-sam/issues)
- [Releases](https://github.com/aws-samples/vpc-cidr-management-api-sam/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
