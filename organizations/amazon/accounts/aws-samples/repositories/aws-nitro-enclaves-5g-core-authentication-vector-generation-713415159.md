# aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation](https://github.com/aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation/blob/main/README.md)
- README blob SHA: 42d14c01479172e8fe812cacdca158af6d995ce0
- README bytes captured: 12738
- README truncated at capture limit: False
- Repository ID: 713415159
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

Deploy a 3GPP Authentication Credential Repository and Processing Function (ARPF) running within a pool of AWS Nitro Enclaves

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-03T11:04:14+00:00

### Short excerpt (up to 300 words)

> [ ] AWS Account

### README headings

- A 5G Network with AWS Nitro Enclaves Authentication Credential Repository and Processing Function
- Preqrequisites for Installation
- Installation Instructions
- Bootstrap the AWS CDK Environment
- Deploy the AWS CDK App to build the software binaries and AMI
- Deploy the AWS CDK App to build the Enclave image file and AMI
- Build the AMIs
- Deploy the AWS CDK App to automate configuration management
- Deploy the AWS Systems Manager Session Document
- Deploy the AWS CDK App to deploy the 5G Core and RAN with ARPF running within AWS Nitro Enclaves
- Start and stop the 5G Core
- Validate your Deployment
- Diving Deeper on the Nitro Enclaves ARPF Implementation
- Alternative Implementation of ARPF deployment with AWS Application Load Balancer
- Cleanup

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Preqrequisites for Installation

> [ ] AWS Account

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| TypeScript | 124,401 |
| Shell | 109,413 |
| Python | 79,703 |
| JavaScript | 11,000 |
| Dockerfile | 7,075 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- ami_build_pipeline/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- configuration_deployment_automation/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- core_ran_arpf_enclave/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- enclave_build_pipeline/cdk/package.json (capture: captured) — dependency clues: @types/jest, @types/node, aws-cdk, aws-cdk-lib, cdk-nag, constructs, jest, source-map-support, ts-jest, ts-node, typescript
- ami_build_pipeline/cdk/imagebuilder/dockerfiles/al2023/Open5gsWebUI/Dockerfile (capture: captured)
- enclave_build_pipeline/cdk/imagebuilder/dockerfiles/al2/NitroEnclaveArpf/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 4
- Forks at capture: 0
- Last updated: 2025-01-30T17:06:04Z
- Last pushed: 2025-04-15T14:53:29Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation)
- [README](https://github.com/aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation/blob/main/README.md)
- [Issues](https://github.com/aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation/issues)
- [Releases](https://github.com/aws-samples/aws-nitro-enclaves-5g-core-authentication-vector-generation/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
