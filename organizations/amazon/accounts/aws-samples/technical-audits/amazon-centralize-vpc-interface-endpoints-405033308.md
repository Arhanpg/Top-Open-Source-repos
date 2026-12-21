# aws-samples/amazon-centralize-vpc-interface-endpoints

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/amazon-centralize-vpc-interface-endpoints
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-21T10:48:04+00:00

## Project purpose

Security and cost are always a top priority for AWS customers when designing their network. Amazon Virtual Private Cloud (Amazon VPC), and it’s related networking components, offer many tools for implementing network connectivity. One such tool is VPC endpoints. Powered by AWS PrivateLink, VPC endpoints are private connections between your VPC and another AWS service without sending traffic over the internet, through a NAT instance, a VPN connection, or AWS Direct Connect. In this blog post, I present hub and spoke design where all the spoke VPCs use an interface VPC endpoint provisioned inside the hub (shared services) VPC. This architecture may help reduce the cost and maintenance for multiple interface VPC endpoints across different VPCs.

## Why this project is used

Centralize access using VPC interface endpoints to access AWS services across multiple VPCs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: aws-cdk.aws-ec2, aws-cdk.aws-route53, aws-cdk.aws-route53-targets, aws-cdk.aws_iam
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: app.py, centralized_vpc_endpoints/centralized_vpc_endpoints_stack.py, lambda/R53Associate.py

## Setup and usage

- Installation: The cdk.json file tells the CDK Toolkit how to execute your app.
- Installation: This project is set up like a standard Python project. The initialization
- Installation: process also creates a virtualenv within this project, stored under the .venv
- Installation: directory. To create the virtualenv it assumes that there is a python3
- Installation: (or python for Windows) executable in your path with access to the venv
- Installation: package. If for any reason the automatic creation of the virtualenv fails,
- Installation: you can create the virtualenv manually.
- Installation: To manually create a virtualenv on MacOS and Linux:

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/amazon-centralize-vpc-interface-endpoints/blob/main/README.md
- README SHA: 288dbdeb364b38a9784b66fbb4cad3c8e6994de1
- Manifests: requirements.txt
- Sampled source files: app.py, centralized_vpc_endpoints/centralized_vpc_endpoints_stack.py, lambda/R53Associate.py
- Git tree state: captured
- Evidence fingerprint: 745f2c9127ef8d182073c7200f6298a8eaa3ab02f5a961a7275dfa5d0bd9e9ab

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
