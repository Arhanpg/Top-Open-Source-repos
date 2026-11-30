# aws-samples/End-to-End-TLS-Encryption-for-Client-Server-WebApps-with-Amazon-VPC-Lattice-TLS-Passthrough

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/End-to-End-TLS-Encryption-for-Client-Server-WebApps-with-Amazon-VPC-Lattice-TLS-Passthrough
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:11:37+00:00

## Project purpose

bash aws cloudformation create-stack \ --stack-name my-stack-name \ --template-body file://path/to/main.yaml \ --parameters \ ParameterKey=LatestAmiId,ParameterValue=/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \ ParameterKey=CertificateArn,ParameterValue=your-certificate-arn \ ParameterKey=SecretString,ParameterValue=your-secret-string \ ParameterKey=LatticeServiceDomain,ParameterValue=your.domain.com \ ParameterKey=Route53PrivateHostedZone,ParameterValue=domain.com \ --capabilities CAPABILITY_NAMED_IAM

## Why this project is used

bash aws cloudformation create-stack \ --stack-name my-stack-name \ --template-body file://path/to/main.yaml \ --parameters \ ParameterKey=LatestAmiId,ParameterValue=/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64 \ ParameterKey=CertificateArn,ParameterValue=your-certificate-arn \ ParameterKey=SecretString,ParameterValue=your-secret-string \ ParameterKey=LatticeServiceDomain,ParameterValue=your.domain.com \ ParameterKey=Route53PrivateHostedZone,ParameterValue=domain.com \ --capabilities CAPABILITY_NAMED_IAM

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/End-to-End-TLS-Encryption-for-Client-Server-WebApps-with-Amazon-VPC-Lattice-TLS-Passthrough/blob/main/README.md
- README SHA: 5452652fbed4f452e9007e18bd1e2f73c7d2de04
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 304c77ff9c73c42a81ee10a3f25db7bc32441e4601127d56c2c6737f9cc38017

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
