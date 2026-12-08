# aws-samples/sample-aws-credits-reporter

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-aws-credits-reporter](https://github.com/aws-samples/sample-aws-credits-reporter)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-aws-credits-reporter/blob/main/README.md)
- README blob SHA: 562ca030e30d62ef19f274f724fe22efe1fea0ce
- README bytes captured: 82960
- README truncated at capture limit: False
- Repository ID: 1470519992
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T06:30:23+00:00

### Short excerpt (up to 300 words)

> The CREDITS DASHBOARD SUMMARY Run every command from A single run is **Python 3.10+** for the This is sample code

### README headings

- AWS Credits Reporter
- Sample code disclaimer
- Table of contents
- Quick install guide (for people and agents)
- Must print the same account id: credits are only returned from the payer account.
- Who may assume the deployer role (ask the user; for example the admin or SSO role
- you are signed in with). Replace ASSUMING_ROLE_NAME:
- Keep superseded code versions for a year, then expire them.
- Staging bucket policy: TLS only, and only the deployer role and your administrator
- role may write or delete code zips. Replace ADMIN_ROLE_ARN_PATTERN (for example
- arn:aws:iam::${ACCOUNT_ID}:role/Admin*).
- CloudFormation service role: CloudFormation uses it to create the resources, so the
- deployer needs no Lambda, IAM, SNS or bucket write permissions of its own.
- A second managed policy holds the alarm, log group and audit trail permissions
- (one managed policy is limited to 6,144 characters).
- Trust policy: only DEPLOYER_PRINCIPAL, no MFA condition, and only through the global or
- us-east-1 STS endpoint (so every assume is logged where the alert rules watch).
- docs/deployer-trust-policy.json is the same policy with the MFA condition already in it
- (it locks out sign-in methods that do not set aws:MultiFactorAuthPresent,
- so test it first).
- How it works
- Lifecycle_Status
- Email layout
- Dashboard summary lines
- Sharing classification
- Requirements and permissions
- Install
- CLI usage
- CLI options
- Notifications

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Dashboard summary lines

> The CREDITS DASHBOARD SUMMARY

### Getting started and usage: Quick install guide (for people and agents)

> Run every command from

### Architecture and design: How it works

> A single run is

### Technology and requirements: Requirements and permissions

> **Python 3.10+** for the

### Limitations and security: Known limitations and hardening options

> This is sample code

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 645,064 |
| Shell | 13,144 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- pyproject.toml (capture: captured) — dependency clues: boto3, hypothesis, moto, pytest, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-11-26T08:30:01Z
- Last pushed: 2026-11-25T17:09:00Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-aws-credits-reporter)
- [README](https://github.com/aws-samples/sample-aws-credits-reporter/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-aws-credits-reporter/issues)
- [Releases](https://github.com/aws-samples/sample-aws-credits-reporter/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
