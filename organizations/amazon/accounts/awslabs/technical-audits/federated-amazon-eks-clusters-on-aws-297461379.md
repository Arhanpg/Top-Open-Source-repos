# awslabs/federated-amazon-eks-clusters-on-aws

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/federated-amazon-eks-clusters-on-aws
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2027-01-02T09:47:28+00:00

## Project purpose

The solution demonstrates federation capabilities between two Amazon EKS (Elastic Kubernetes Service) clusters through a secured VPC peering connection. Federation is done by using the official Kubernetes KubeFed project. The following scenarios could benefit from Amazon EKS cluster’s federation but not limited to them:

## Why this project is used

The solution demonstrates federation capabilities between two Amazon EKS (Elastic Kubernetes Service) clusters through a secured VPC peering connection. Federation is done by using the official Kubernetes KubeFed project.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @aws-cdk/assert, @aws-cdk/aws-ec2, @aws-cdk/core, @types/jest, @types/node, aws-cdk, aws-sdk-mock, boto3, jest, pyyaml, requests, source-map-support, ts-jest, ts-node, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: source/cdk-vpc-peering/src/index.ts, source/cdk-vpc-peering/src/vpc-peering-construct.ts, source/cdk-vpc-peering/src/vpc-stub.ts, deployment/build-s3-dist.sh

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/federated-amazon-eks-clusters-on-aws/blob/master/README.md
- README SHA: 8be7a035f4ef87c10310ddfcb8da6096e48d6632
- Manifests: source/cdk-vpc-peering/package.json, source/eksfedctl/requirements.txt
- Sampled source files: source/cdk-vpc-peering/src/index.ts, source/cdk-vpc-peering/src/vpc-peering-construct.ts, source/cdk-vpc-peering/src/vpc-stub.ts, deployment/build-s3-dist.sh
- Git tree state: captured
- Evidence fingerprint: 49467ceb32fffca2d30d1cb4f3869494252e62a770908c556cbcc198298e6b41

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
