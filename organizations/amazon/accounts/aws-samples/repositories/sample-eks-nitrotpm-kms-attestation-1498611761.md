# aws-samples/sample-eks-nitrotpm-kms-attestation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-eks-nitrotpm-kms-attestation](https://github.com/aws-samples/sample-eks-nitrotpm-kms-attestation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-eks-nitrotpm-kms-attestation/blob/main/README.md)
- README blob SHA: 710dabe2a1d5d25aa1218f7a4c4ad9a584c53d69
- README bytes captured: 50548
- README truncated at capture limit: False
- Repository ID: 1498611761
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-20T21:20:39+00:00

### Short excerpt (up to 300 words)

> START-HERE.md who reads what The lp flow has A dedicated AWS account See CONTRIBUTING for more

### README headings

- Release secrets only to signed container images on attested Amazon EKS nodes with NitroTPM, AWS KMS and cosign
- What is inside
- Safety: what the scripts do
- Requirements
- Usage
- 1. Operator: fill in `lp/lp.env` and put crictl in place
- https://github.com/kubernetes-sigs/cri-tools/releases/download/v1.34.0/crictl-v1.34.0-linux-amd64.tar.gz
- https://github.com/kubernetes-sigs/cri-tools/releases/download/v1.34.0/crictl-v1.34.0-linux-amd64.tar.gz.sha256
- 2. Administrator, once: least-privilege ops policy and permissions boundary
- 3. Operator, on the ops machine
- 4. Onboard your own application
- your CI has pushed the image to the ECR repository <PREFIX>-demo (no docker on the ops machine)
- 5. Check node health
- 6. Release and rollback of the approved PCR list
- roll the node group to the new AMI, check that a pod on the new node gets the secret (bash phase2/tests/e2e-p2.sh c1)
- 7. Clean up
- Phase 1 and phase 2 in short
- Run the low-level scripts one by one
- Phase 1: deploy
- Phase 1: your own application
- Alternative credentials and cosign versions
- Phase 2: build the Attestable EKS node AMI
- renders /etc/key-broker/config.json from PREFIX, writes the NodeConfig of this cluster (phase2/build/40-nodeconfig.sh), stops if the cluster name or
- endpoint do not match describe-cluster; done marker /root/p2/eks-prod1.done, summary /root/p2/eks-prod1.txt with pcr_measurements.json (PCR4/7/12)
- Clean up the low-level resources
- Permissions
- Script options
- How to read the results
- Output files
- Measured results and limits

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: What is inside

> START-HERE.md who reads what

### Getting started and usage: Usage

> The lp flow has

### Technology and requirements: Requirements

> A dedicated AWS account

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 387,465 |
| Python | 93,247 |
| Smarty | 27,477 |
| Dockerfile | 1,498 |
| Go Template | 312 |
| Standard ML | 96 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- broker/Dockerfile (capture: captured)
- demo/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 0
- Forks at capture: 0
- Last updated: 2026-12-16T05:58:10Z
- Last pushed: 2026-12-16T02:21:47Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-eks-nitrotpm-kms-attestation)
- [README](https://github.com/aws-samples/sample-eks-nitrotpm-kms-attestation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-eks-nitrotpm-kms-attestation/issues)
- [Releases](https://github.com/aws-samples/sample-eks-nitrotpm-kms-attestation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
