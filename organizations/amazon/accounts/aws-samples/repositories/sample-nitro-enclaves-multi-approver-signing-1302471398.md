# aws-samples/sample-nitro-enclaves-multi-approver-signing

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nitro-enclaves-multi-approver-signing](https://github.com/aws-samples/sample-nitro-enclaves-multi-approver-signing)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nitro-enclaves-multi-approver-signing/blob/main/README.md)
- README blob SHA: 8ca9657a7b9f33a4b330dd0b79a8c0adfd864397
- README bytes captured: 14319
- README truncated at capture limit: False
- Repository ID: 1302471398
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Enforce 2-of-3 human approval and a transaction-policy engine INSIDE an AWS Nitro Enclave before a blockchain key signs. The enclave decodes ERC-20 calldata and judges the real recipient/amount, and the approver set is baked into PCR0 — so a compromised backend can neither bypass consensus nor inject a fake approver. KMS attestation gates key use

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:22:13+00:00

### Short excerpt (up to 300 words)

> 3 Approver browsers EC2 An AWS account and The security group has

### README headings

- In-Enclave Multi-Approver Transaction Signing on AWS Nitro Enclaves
- Architecture
- Prerequisites
- Deploy
- Step 1 — deploy. KMS is locked to a fail-closed placeholder PCR0; the instance boots in a private
- subnet, builds the enclave image, and a watchdog runs it. Read back the real PCR0:
- Step 2 — re-deploy, locking the KMS key policy to the real PCR0. Only an enclave running THIS
- exact image (including this exact enrolled registry) can decrypt from now on.
- Use it
- Project structure
- Cost
- Cleanup
- Security
- License

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: Architecture

> 3 Approver browsers EC2

### Technology and requirements: Prerequisites

> An AWS account and

### Limitations and security: Security

> The security group has

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 94,305 |
| HTML | 23,270 |
| Shell | 8,144 |
| Dockerfile | 794 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- enclave/Dockerfile (capture: captured)
- enclave/requirements.txt (capture: captured) — dependency clues: ecdsa
- parent/requirements.txt (capture: captured) — dependency clues: boto3, ecdsa
- iac/cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, cdk-nag, constructs

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2026-07-22T07:47:37Z
- Last pushed: 2026-07-16T08:26:14Z
- Topics: attestation, aws-kms, aws-nitro-enclaves, multi-party-approval, pcr0, policy-engine

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nitro-enclaves-multi-approver-signing)
- [README](https://github.com/aws-samples/sample-nitro-enclaves-multi-approver-signing/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nitro-enclaves-multi-approver-signing/issues)
- [Releases](https://github.com/aws-samples/sample-nitro-enclaves-multi-approver-signing/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
