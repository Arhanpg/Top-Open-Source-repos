# aws-samples/sample-lambda-auditor

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-lambda-auditor](https://github.com/aws-samples/sample-lambda-auditor)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-lambda-auditor/blob/main/README.md)
- README blob SHA: d81c45bbf67f4000e38cd03dd07ee53c9fb10696
- README bytes captured: 19877
- README truncated at capture limit: False
- Repository ID: 1196631723
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T17:34:51+00:00

### Short excerpt (up to 300 words)

> python -m lambda_auditor.cli --summary-only pip install -r requirements.txt Lambda Auditor follows a Lambda Auditor performs static

### README headings

- Lambda Auditor
- Installation
- Usage
- Scan all regions (default)
- Scan specific regions
- Custom output directory
- Use a specific AWS profile
- Skip geo-map rendering
- Env-var scanning only (skip deployment package downloads — faster, lower cost)
- Only scan Python and JavaScript files in deployment packages
- Scan all default file types except JSON and YAML
- Parallel scanning with 20 threads (default: 10)
- Filter functions by name pattern (glob-style)
- Filter by exact names (comma-separated)
- Mix of exact names and patterns
- Exclude functions by name or pattern
- Combine include and exclude
- Summary-only HTML report (no per-function cards — faster for large fleets)
- Minimum IAM Policy
- Authentication
- Recommended: Use `aws login` (not long-term access keys)
- Option 1: `aws login` (simplest — works with console credentials)
- Authenticate (opens browser)
- Or authenticate with a specific profile
- Run the auditor
- End session when done
- Option 2: `aws sso login` (for IAM Identity Center / SSO users)
- Follow the prompts: SSO start URL, region, account, role, profile name
- If you must use access keys (least preferred)
- Enter your Access Key ID, Secret Access Key, region, output format

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Summary-only HTML report (no per-function cards — faster for large fleets)

> python -m lambda_auditor.cli --summary-only

### Getting started and usage: Installation

> pip install -r requirements.txt

### Architecture and design: How It Works

> Lambda Auditor follows a

### Limitations and security: Limitations

> Lambda Auditor performs static

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 193,778 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: boto3, cartopy, hypothesis, matplotlib, pytest, requests

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-03-31T03:48:50Z
- Last pushed: 2026-03-31T03:41:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-lambda-auditor)
- [README](https://github.com/aws-samples/sample-lambda-auditor/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-lambda-auditor/issues)
- [Releases](https://github.com/aws-samples/sample-lambda-auditor/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
