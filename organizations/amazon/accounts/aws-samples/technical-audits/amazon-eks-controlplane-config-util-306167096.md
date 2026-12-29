# aws-samples/amazon-eks-controlplane-config-util

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-eks-controlplane-config-util
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-29T21:51:11+00:00

## Project purpose

You can use this utility to configure Amazon EKS control plane endpoint access and logging with CloudFormation.

## Why this project is used

You can use this utility to configure Amazon EKS control plane endpoint access and logging with CloudFormation.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: crhelper
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: functions/ConfigureEKSControlPlane/lambda_function.py

## Setup and usage

No setup information established.

## Limitations and caveats

- Limitations: The CloudFormation custom resource relies on Lambda function to update Amazon EKS cluster.
- Limitations: So, the cluster updates are bound by Lambda's 15 minutes per execution limit.
- Limitations: In the unlikely scenario that your CloudFormation stack fails during cluster configuration update [step 3],
- Limitations: check the cluster state from Amazon EKS console and update the CloudFormation stack accordingly.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-eks-controlplane-config-util/blob/main/README.md
- README SHA: 5aa5412f386f780ef0dd57f2b3c06b2bb1a698e2
- Manifests: functions/ConfigureEKSControlPlane/requirements.txt
- Sampled source files: functions/ConfigureEKSControlPlane/lambda_function.py
- Git tree state: captured
- Evidence fingerprint: 8a2c7156b255fea9882a326c1153c0a3c5ab170f97ff8aa274fbd2ab03573989

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
