# awslabs/aws-az-failure-chaostoolkit

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-az-failure-chaostoolkit
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T08:36:32+00:00

## Project purpose

> Warning: You are strongly advised to only utilize this extension in environments with non-production workloads, as the actions may cause unwanted downtime to your users. Be sure to check if there are any production workloads running in the target AWS account before running Chaos Toolkit experiments with this extension.

## Why this project is used

Custom Chaos Toolkit extension to simulate AZ failure/failover on supported AWS resources

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: @types/node, aws-cdk, aws-cdk-lib, boto3, chaostoolkit-lib, constructs, ts-node, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: integration/ec2/cdk/app.ts, azchaosaws/__init__.py, azchaosaws/asg/__init__.py, azchaosaws/asg/actions.py

## Setup and usage

- Usage: To use the actions from this package, add the blocks of code below to your Chaos Toolkit experiment file. Replace TagKey1 and TagValue1 with the appropriate key-value pair you tagged your resources with. Replace the value of az argument with an availability zone of your choice.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/awslabs/aws-az-failure-chaostoolkit/blob/main/README.md
- README SHA: 3540e78c5daf3ef9bfaf8d807507413461ef396a
- Manifests: Makefile, requirements.txt, setup.py, integration/ec2/cdk/package.json
- Sampled source files: integration/ec2/cdk/app.ts, azchaosaws/__init__.py, azchaosaws/asg/actions.py
- Git tree state: captured
- Evidence fingerprint: 1eba41373477176a4c3f58dc2fbdabc5572b4270ab756c5088817b23acc47f54

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
