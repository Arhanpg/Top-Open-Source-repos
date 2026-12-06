# aws-samples/private5g-cloud-deployment

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/private5g-cloud-deployment](https://github.com/aws-samples/private5g-cloud-deployment)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/private5g-cloud-deployment/blob/main/README.md)
- README blob SHA: a098746d4168f78dcfed06f6ff7bcaa89f952db1
- README bytes captured: 20854
- README truncated at capture limit: False
- Repository ID: 715371118
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-06T00:38:17+00:00

### Short excerpt (up to 300 words)

> Install the CDK curl

### README headings

- private5g-cloud-deployment
- Overview
- This source introduces how to deploy 5G Core on AWS Cloud for a private 5G service and build and operate a CI/CD pipeline.
- Download
- Procedure to follow:
- Step1. Pre-install:
- Ensure that Virtual env is applied before the shell prompt.
- (.venv)username@hostname$
- Step2. Configure your infrastructure:
- Step3. Configure your CI/CD pipeline:
- Step4. Deploying 5G core:
- SMF Pod -> UPF Pod
- SMF Pod -> AMF Pod
- Step5. Connect to On-Prem with a VPN:
- Step6. Configure your test environment:
- List of AMF address information
- List of supported S-NSSAIs by this gNB
- Indicates whether or not SCTP stream number errors should be ignored.
- IMSI number of the UE. IMSI = [MCC|MNC|MSISDN] (In total 15 digits)
- Mobile Country Code value of HPLMN
- Mobile Network Code value of HPLMN (2 or 3 digits)
- SUCI Protection Scheme : 0 for Null-scheme, 1 for Profile A and 2 for Profile B
- Home Network Public Key for protecting with SUCI Profile A
- Home Network Public Key ID for protecting with SUCI Profile A
- Routing Indicator
- Permanent subscription key
- Operator code (OP or OPC) of the UE
- This value specifies the OP type and it can be either 'OP' or 'OPC'
- Authentication Management Field (AMF) value
- IMEI number of the device. It is used if no SUPI is provided

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Getting started and usage: Step1. Pre-install:

> Install the CDK curl

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 41,363 |
| Dockerfile | 1,673 |
| Batchfile | 437 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- app-cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, constructs, pyyaml
- my_open5gs/Dockerfile (capture: captured)
- helm_chart/open5gs-helm-charts_nomultus/Chart.yaml (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: True
- Fork: False
- Disabled: False
- Licence SPDX: NOASSERTION
- Stars at capture: 5
- Forks at capture: 3
- Last updated: 2026-01-22T00:24:31Z
- Last pushed: 2023-11-07T02:29:17Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/private5g-cloud-deployment)
- [README](https://github.com/aws-samples/private5g-cloud-deployment/blob/main/README.md)
- [Issues](https://github.com/aws-samples/private5g-cloud-deployment/issues)
- [Releases](https://github.com/aws-samples/private5g-cloud-deployment/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
