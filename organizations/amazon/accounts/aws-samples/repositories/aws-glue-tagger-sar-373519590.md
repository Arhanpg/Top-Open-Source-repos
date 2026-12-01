# aws-samples/aws-glue-tagger-sar

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-glue-tagger-sar](https://github.com/aws-samples/aws-glue-tagger-sar)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-glue-tagger-sar/blob/main/README.md)
- README blob SHA: 182420973be8dafb9c6dde0d339cdca3893cffbc
- README bytes captured: 6724
- README truncated at capture limit: False
- Repository ID: 373519590
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-01T16:16:03+00:00

### Short excerpt (up to 300 words)

> There are the following See CONTRIBUTING for more

### README headings

- AWS Glue Tagger
- **Usage**
- Add SAR application to your stack.
- **Tagging AWS Glue Resources**
- Create Custom Resource (CR) to tag Glue resources (propagate parent stack tags)
- NOTE: Use !ImportValue GlueTaggerFunction as ServiceToken for the CR if the CR is in a different stack than the SAR application
- NOTE: Use !GetAtt AWSGlueTagger.Outputs.GlueTagger as ServiceToken for the CR if the CR is within the same stack as the SAR application
- Create Custom Resource (CR) to tag Glue resources (propagate specified tags in Custom Resource)
- NOTE: Use !ImportValue GlueTaggerFunction as ServiceToken for the CR if the CR is in a different stack than the SAR application
- NOTE: Use !GetAtt AWSGlueTaggerLogicalID.Outputs.GlueTagger as ServiceToken for the CR if the CR is within the same stack as the SAR application
- Package test stack template
- Deploy test stack
- Development
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: **Usage**

> There are the following

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 2,505 |
| Shell | 851 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infrastructure/glue_tagger_cr/requirements.txt (capture: captured) — dependency clues: crhelper

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 1
- Last updated: 2025-03-25T12:21:34Z
- Last pushed: 2022-08-17T17:30:23Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-glue-tagger-sar)
- [README](https://github.com/aws-samples/aws-glue-tagger-sar/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-glue-tagger-sar/issues)
- [Releases](https://github.com/aws-samples/aws-glue-tagger-sar/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
