# aws-samples/howto-runtime-attestation-on-aws

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/howto-runtime-attestation-on-aws](https://github.com/aws-samples/howto-runtime-attestation-on-aws)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/howto-runtime-attestation-on-aws/blob/main/README.md)
- README blob SHA: 6d5285e5ff617ea66a210ad8f39599ce28f8f3d0
- README bytes captured: 22156
- README truncated at capture limit: False
- Repository ID: 887589829
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T12:27:37+00:00

### Short excerpt (up to 300 words)

> sudo target/release/sevctl ok Build See CONTRIBUTING for more

### README headings

- Runtime Attestation
- Status
- How to check for Regions with m6a or m7a Metal Instances?
- Option 1: Deploy the Infrastructure via the AWS Console
- Build SEV-SNP Support with Ubuntu
- cargo install --path .
- cargo install --path .
- Build a new kernel to get support for SEV-SNP
- Update cmdline: add mem_encrypt=on kvm_amd.sev=1 iommu=nopt to GRUB_CMDLINE_LINUX_DEFAULT in /etc/default/grub.d/50-cloudimg-settings.cfg
- Download Stable Kernel 6.11.5
- Or Download Mainline Kernel 6.11
- Build and Install the Kernel
- Faster, only necessary binaries.
- Rebot (or kexec)
- Adapt accordingly
- Validate the Host SEV-SNP Support
- Build Host Capabilities: QEMU, OVMF
- Option 2: Deploy the Infrastructure via AWS CDK
- Instal and Bootstrap the AWS CDK Environment
- Deploy the AWS Systems Manager Session Document
- Deploy the CDK Application
- Connect to the Instance
- Or cdk/bin/connect-to-intance-via-ssm-session.sh bare-metal-0 0 $REGION
- Test the EKS Worker node
- Guest Setup
- Install Ubuntu
- Test the Guest
- Testing a New Kernel from the Host
- Install
- Further Useful Commands

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: cargo install --path .

> sudo target/release/sevctl ok Build

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 30,237 |
| Shell | 6,545 |
| JavaScript | 3,485 |
| Python | 1,737 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 11
- Forks at capture: 1
- Last updated: 2026-11-06T15:55:46Z
- Last pushed: 2025-04-15T14:54:28Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/howto-runtime-attestation-on-aws)
- [README](https://github.com/aws-samples/howto-runtime-attestation-on-aws/blob/main/README.md)
- [Issues](https://github.com/aws-samples/howto-runtime-attestation-on-aws/issues)
- [Releases](https://github.com/aws-samples/howto-runtime-attestation-on-aws/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
