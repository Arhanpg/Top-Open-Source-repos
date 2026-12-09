# aws-samples/sample-iam-idc-application-discovery-reporting

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-iam-idc-application-discovery-reporting](https://github.com/aws-samples/sample-iam-idc-application-discovery-reporting)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-iam-idc-application-discovery-reporting/blob/main/README.md)
- README blob SHA: 4e2d8cbb58c09fedea1d82fe610949b0536f9142
- README bytes captured: 30001
- README truncated at capture limit: False
- Repository ID: 1291616639
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Sample solution providing continuous visibility into AWS IAM Identity Center applications, user and group assignments, and access patterns with an optional mechanism for near real-time enforcement of your assignment naming conventions.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:39:15+00:00

### Short excerpt (up to 300 words)

> The two solutions are An AWS Organization with This solution deploys with

### README headings

- Automate IAM Identity Center governance with continuous discovery and reporting
- Solutions
- [Reporting](./identity-center-reporting/) — baseline visibility
- [Reactive monitoring](./identity-center-remediation/) — optional enforcement
- Prerequisites
- Architecture
- Reporting stack — scheduled discovery and on-demand CSV exports
- Reactive monitoring stack — event-driven naming-convention enforcement
- How the solution works
- 1. Scheduled discovery (reporting)
- 2. Generating reports (reporting)
- 3. Reactive monitoring (optional enforcement)
- Why two paths?
- Deploy
- Deploy the reporting solution (baseline visibility)
- 1. Clone the solution repository
- 2. Create a virtualenv on Python 3.12 and install dependencies.
- Use python3.12 explicitly, not bare `python3`: aws-cdk-lib requires >= 3.10,
- and on macOS `python3` is still the system 3.9, where this install fails with
- "No matching distribution found for aws-cdk-lib" rather than a version error.
- 3. Bootstrap the CDK (if you haven't already in this account/Region)
- 4. (Optional) Validate before deploying: synthesize the template and run the tests
- 5. Generate the cross-account ExternalId. Required, no default — keep it, the
- member-account roles must be deployed with the same value.
- 6. Deploy the solution. AllowedIpRange restricts API Gateway and presigned-URL
- access — set it to your network's CIDR (default 0.0.0.0/0 allows all).
- Deploy the reactive monitoring solution (optional enforcement)
- Validate the deployment
- 1. Stack status should be CREATE_COMPLETE or UPDATE_COMPLETE
- 2. The deploying credentials (and by extension the account) can list

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> The two solutions are

### Technology and requirements: Prerequisites

> An AWS Organization with

### Limitations and security: Security

> This solution deploys with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 1,194,596 |
| TypeScript | 36,272 |
| JavaScript | 2,534 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- identity-center-remediation/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- identity-center-reporting/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, black, boto3, botocore, cdk-nag, constructs, coverage, flake8, moto, mypy, pytest, pytest-cov, pytest-mock, pytest-xdist, python-dateutil, requests, responses
- identity-center-remediation/lambda/requirements.txt (capture: captured) — dependency clues: boto3, hypothesis, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-08-27T19:17:25Z
- Last pushed: 2026-11-02T08:38:32Z
- Topics: aws-iam-identity-center

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-iam-idc-application-discovery-reporting)
- [README](https://github.com/aws-samples/sample-iam-idc-application-discovery-reporting/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-iam-idc-application-discovery-reporting/issues)
- [Releases](https://github.com/aws-samples/sample-iam-idc-application-discovery-reporting/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
