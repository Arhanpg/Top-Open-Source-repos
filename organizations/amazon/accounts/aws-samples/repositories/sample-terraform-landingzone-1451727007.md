# aws-samples/sample-terraform-landingzone

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-terraform-landingzone](https://github.com/aws-samples/sample-terraform-landingzone)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-terraform-landingzone/blob/main/README.md)
- README blob SHA: 7690b1e1e5fae295f3b9aac5f5261f7a48dce200
- README bytes captured: 4171
- README truncated at capture limit: False
- Repository ID: 1451727007
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-11T07:53:22+00:00

### Short excerpt (up to 300 words)

> Prerequisites: Terraform >= 1.14, The stacks run with

### README headings

- Terraform Landing Zone
- Quick start
- 1. Configure: copy the examples, then edit env/common.hcl
- (region, profile, module toggles, accounts)
- 2. S3 backend only: in env/common.hcl set state_backend = "s3" and replace
- the placeholder state_bucket_name and lock_table_name with real names,
- then create them with the line below (remove its leading "# ").
- With the default state_backend = "local", skip this step.
- (cd stacks/management/bootstrap && terragrunt apply)
- 3. Deploy (from the repository root; each subshell returns there)
- Security considerations
- Cost
- Module dependencies
- Directory layout
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Quick start

> Prerequisites: Terraform >= 1.14,

### Limitations and security: Security considerations

> The stacks run with

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| HCL | 3,944,135 |
| Python | 390,313 |
| Shell | 12,814 |
| Dockerfile | 6,152 |
| Makefile | 3,944 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- tools/local-test/requirements.txt (capture: captured) — dependency clues: checkov, hypothesis, pytest

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-11-18T19:20:16Z
- Last pushed: 2026-12-04T22:40:37Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-terraform-landingzone)
- [README](https://github.com/aws-samples/sample-terraform-landingzone/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-terraform-landingzone/issues)
- [Releases](https://github.com/aws-samples/sample-terraform-landingzone/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
