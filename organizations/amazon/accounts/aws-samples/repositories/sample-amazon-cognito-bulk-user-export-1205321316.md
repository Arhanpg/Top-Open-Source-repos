# aws-samples/sample-amazon-cognito-bulk-user-export

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-amazon-cognito-bulk-user-export](https://github.com/aws-samples/sample-amazon-cognito-bulk-user-export)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-amazon-cognito-bulk-user-export/blob/main/README.md)
- README blob SHA: dfbd55b25ae1ce25f900c3b0fca4356dd6dd9d6f
- README bytes captured: 22358
- README truncated at capture limit: False
- Repository ID: 1205321316
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Two Python scripts for exporting users from an Amazon Cognito User Pool to CSV file(s) formatted and ready for bulk import into another User Pool.  This DOES NOT include exporting of passwords.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-08T04:48:17+00:00

### Short excerpt (up to 300 words)

> Python 3.11+ boto3 AWS These scripts export sensitive

### README headings

- Amazon Cognito User Pool Bulk User Export
- Goal
- Two Versions Available
- 1. Standard Version (`export_cognito_users_AdminGetUser.py`)
- 2. Fast Version (`export_cognito_users_ListUser.py`)
- Version Comparison
- How the Scripts Work: Technical Flow
- Standard Version (with AdminGetUser)
- Fast Version (ListUsers-only)
- When to Use Each Version
- Use Standard Version When:
- Use Fast Version When:
- Requirements
- Parameters
- Required Parameters
- Optional Parameters
- Sign-In Option Explained
- Example Usage
- Example 1: Basic Export with Email Sign-In (Fast Version)
- Fastest option for large user pools
- Example 2: Export with MFA Preservation (Standard Version)
- Use when you need to preserve MFA settings
- Example 3: Phone Number Sign-In with Custom Throttle (Fast Version)
- Reduce throttle if hitting rate limits
- Example 4: Export with Smaller File Sizes (Fast Version)
- Create files with 100k users each instead of 500k
- Example 5: Full Configuration for Production Migration (Standard Version)
- Standard version with all options for production use
- Example 6: Export with Encryption (Either Version)
- Encrypt exported CSV files with a passphrase

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Technology and requirements: Requirements

> Python 3.11+ boto3 AWS

### Limitations and security: Security Best Practices

> These scripts export sensitive

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 39,193 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- requirements.txt (capture: captured) — dependency clues: aws-encryption-sdk, boto3

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-09-29T16:26:05Z
- Last pushed: 2026-04-13T13:47:03Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-amazon-cognito-bulk-user-export)
- [README](https://github.com/aws-samples/sample-amazon-cognito-bulk-user-export/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-amazon-cognito-bulk-user-export/issues)
- [Releases](https://github.com/aws-samples/sample-amazon-cognito-bulk-user-export/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
