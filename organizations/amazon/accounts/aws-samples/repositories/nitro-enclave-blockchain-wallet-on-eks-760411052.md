# aws-samples/nitro-enclave-blockchain-wallet-on-eks

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/nitro-enclave-blockchain-wallet-on-eks](https://github.com/aws-samples/nitro-enclave-blockchain-wallet-on-eks)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/nitro-enclave-blockchain-wallet-on-eks/blob/main/README.md)
- README blob SHA: c18f61f8a7b0a34c5077a9f2290aac551d11e65e
- README bytes captured: 24510
- README truncated at capture limit: False
- Repository ID: 760411052
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

AWS Nitro Enclave based blockchain workload on Amazon EKS

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-05T23:33:20+00:00

### Short excerpt (up to 300 words)

> The following diagram depicts An AWS account An See CONTRIBUTING for more

### README headings

- Secure Blockchain Workloads using AWS Nitro Enclaves on EKS
- kmstool-cli
- EKS Deployment - Architecture
- Development, Integration Tests and Requests
- Application
- e2e Integration Test
- Requests
- Deployment
- Prerequisites
- AWS CDK and Stack Dependencies
- EKS Cluster Deployment
- Ethereum App Stack Deployment
- Notes on cross-platform deployments
- Deployment
- How to use Application
- get role arn
- get url
- assume rest api role
- Cleanup
- Ethereum Key Generator <a name="create_or_import_key"></a>
- Explanation
- Ethereum Signer Application
- Explanation
- Notes
- Metrics
- Notes on High Availability
- Notes on Isolation Properties
- Notes on Port Collisions
- Troubleshooting
- Docker Image Pull Error (failed to unpack image on snapshotter overlayfs)

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Architecture and design: EKS Deployment - Architecture

> The following diagram depicts

### Technology and requirements: Prerequisites

> An AWS account An

### Limitations and security: Security

> See CONTRIBUTING for more

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Go | 115,300 |
| Shell | 47,281 |
| Python | 35,829 |
| Dockerfile | 4,920 |
| Makefile | 614 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- requirements.txt (capture: captured) — dependency clues: GitPython, PyYAML, aws-cdk-lib, aws-cdk.lambda-layer-kubectl-v33, cdk-nag, constructs, requests
- applications/ethereum-signer/go.mod (capture: captured) — dependency clues: github.com/aws/aws-lambda-go, github.com/aws/aws-sdk-go-v2, github.com/aws/aws-sdk-go-v2/config, github.com/aws/aws-sdk-go-v2/credentials, github.com/aws/aws-sdk-go-v2/feature/dynamodb/attributevalue, github.com/aws/aws-sdk-go-v2/feature/ec2/imds, github.com/aws/aws-sdk-go-v2/internal/configsources, github.com/aws/aws-sdk-go-v2/internal/endpoints/v2, github.com/aws/aws-sdk-go-v2/internal/ini, github.com/aws/aws-sdk-go-v2/service/dynamodb, github.com/aws/aws-sdk-go-v2/service/dynamodbstreams, github.com/aws/aws-sdk-go-v2/service/internal/accept-encoding, github.com/aws/aws-sdk-go-v2/service/internal/endpoint-discovery, github.com/aws/aws-sdk-go-v2/service/internal/presigned-url, github.com/aws/aws-sdk-go-v2/service/kms, github.com/aws/aws-sdk-go-v2/service/sso, github.com/aws/aws-sdk-go-v2/service/ssooidc, github.com/aws/aws-sdk-go-v2/service/sts, github.com/aws/smithy-go, github.com/bits-and-blooms/bitset
- applications/ethereum-signer/images/key-generator_enclave/Dockerfile (capture: captured)
- applications/ethereum-signer/images/key-generator_pod/Dockerfile (capture: captured)
- applications/ethereum-signer/images/lambda/Dockerfile (capture: captured)

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 13
- Forks at capture: 4
- Last updated: 2026-04-09T03:31:02Z
- Last pushed: 2026-02-03T16:21:41Z
- Topics: blockchain, confidential-computing, etherenum, kubernetes

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/nitro-enclave-blockchain-wallet-on-eks)
- [README](https://github.com/aws-samples/nitro-enclave-blockchain-wallet-on-eks/blob/main/README.md)
- [Issues](https://github.com/aws-samples/nitro-enclave-blockchain-wallet-on-eks/issues)
- [Releases](https://github.com/aws-samples/nitro-enclave-blockchain-wallet-on-eks/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
