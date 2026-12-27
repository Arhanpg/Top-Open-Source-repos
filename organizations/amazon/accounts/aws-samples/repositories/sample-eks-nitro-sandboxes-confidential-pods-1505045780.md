# aws-samples/sample-eks-nitro-sandboxes-confidential-pods

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-nitro-sandboxes-confidential-pods](https://github.com/aws-samples/sample-eks-nitro-sandboxes-confidential-pods)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-nitro-sandboxes-confidential-pods/blob/main/README.md)
- README blob SHA: c8b740dcff4a2cacf147edf0fda9c1186c80815a
- README bytes captured: 28399
- README truncated at capture limit: False
- Repository ID: 1505045780
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-27T21:53:03+00:00

### Short excerpt (up to 300 words)

> START-HERE.md who reads what The commands run from A dedicated AWS account See CONTRIBUTING for more

### README headings

- Release secrets only to approved pods in Nitro Sandboxes on Amazon EKS with AWS KMS attestation
- What is inside
- Safety: what the scripts do
- Requirements
- Usage
- 1. Operator: fill in `lp/lp.env` and put the Firecracker files in place
- download firecracker-v1.18.0-x86_64.tgz and firecracker-v1.18.0-x86_64.tgz.sha256.txt into lp/vendor/
- (https://github.com/firecracker-microvm/firecracker/releases/tag/v1.18.0, see lp/vendor/README.md)
- 2. Administrator, once: least-privilege ops policies, permissions boundary, cluster preparation
- 3. Operator, on the ops machine: check the environment, then deploy
- 4. Onboard your own application
- 5. Check node health
- 6. Clean up
- Script options
- How to read the results
- Output files
- Measured results and limits
- Permissions
- Third-party software
- Sample code notice
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is inside

> START-HERE.md who reads what

### Getting started and usage: Usage

> The commands run from

### Technology and requirements: Requirements

> A dedicated AWS account

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 318,313 |
| Python | 105,085 |
| Smarty | 22,213 |
| jq | 3,867 |
| Dockerfile | 1,519 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- infra/demo/Dockerfile (capture: captured)
- infra/demo/requirements.txt (capture: captured) — dependency clues: asn1crypto, boto3, cbor2, cryptography

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-21T02:31:07Z
- Last pushed: 2026-12-21T02:39:24Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-nitro-sandboxes-confidential-pods)
- [README](https://github.com/aws-samples/sample-eks-nitro-sandboxes-confidential-pods/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-nitro-sandboxes-confidential-pods/issues)
- [Releases](https://github.com/aws-samples/sample-eks-nitro-sandboxes-confidential-pods/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
