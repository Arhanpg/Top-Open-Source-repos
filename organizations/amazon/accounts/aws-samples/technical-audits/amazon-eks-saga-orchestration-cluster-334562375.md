# aws-samples/amazon-eks-saga-orchestration-cluster

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-saga-orchestration-cluster
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T21:16:23+00:00

## Project purpose

// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved. // SPDX-License-Identifier: CC-BY-SA-4.0

## Why this project is used

// Copyright Amazon.com, Inc. or its affiliates. All Rights Reserved. // SPDX-License-Identifier: CC-BY-SA-4.0

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: scripts/cleanup.sh, scripts/elb.sh, scripts/rds.sh

## Setup and usage

- Usage: To install the cluster for **Orchestration** demo, see here.
- Usage: To remove the cluster and related objects, run the following commands.
- Usage: export RDS_DB_ID=eks-saga-db
- Usage: export EKS_VPC=aws eks describe-cluster --name eks-saga-orchestration --query 'cluster.resourcesVpcConfig.vpcId' --output text
- Usage: export RDS_VPC=aws rds describe-db-instances --db-instance-identifier ${RDS_DB_ID} --query 'DBInstances[0].DBSubnetGroup.VpcId' --output text
- Usage: git clone ${GIT_URL}/amazon-eks-saga-orchestration-cluster
- Usage: cd amazon-eks-saga-orchestration-cluster/scripts
- Usage: ./cleanup.sh ${ACCOUNT_ID} eks-saga-db ${EKS_VPC} ${RDS_VPC}

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-saga-orchestration-cluster/blob/main/README.md
- README SHA: 4fb2a43edf8c2e509a0b5e0ef86412df54fa3f81
- Manifests: none
- Sampled source files: scripts/cleanup.sh, scripts/elb.sh, scripts/rds.sh
- Git tree state: captured
- Evidence fingerprint: d1790c5f4eec6e91322e8e355c953c728af3b173aa9644eae274a1581a89c863

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
