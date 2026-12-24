# awslabs/aws-greengrass-labs-component-for-the-things-stack-lorawan

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-component-for-the-things-stack-lorawan
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:18:19+00:00

## Project purpose

The Things Stack is an open-source LoRaWAN stack. Users can deploy the stack as Open Source (free) or Enterprise (requires a license) from images available on Docker Hub.

## Why this project is used

The Things Stack packaged as an AWS IoT Greengrass component

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, TypeScript, Shell, JavaScript
- Frameworks/libraries: Unknown / not established
- Dependency names: @swc/core, @swc/jest, @types/jest, @types/node, PyYAML, aws-cdk, aws-cdk-lib, awsiot, awsiotsdk, bandit, boto3, cdk-nag, constructs, jest, mypy, pylint, pytest, pytest-cov, pytest-mock, tsx, typescript
- Build/package tools: npm-compatible manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cicd/lib/cicd-stack.ts, artifacts/config.py, artifacts/install.py, artifacts/secret.py

## Setup and usage

- Getting Started: You can choose between two ways to get started: Quickstart or Slowstart.
- Getting Started: All scripts are compatible with Linux, Mac or Windows operating systems, provided a Bash environment is available.
- Quickstart: The **quickstart.sh** bash script is supplied to help you get going fast. For experimentation in non-production settings.
- Quickstart: Before running the script, users must:
- Quickstart: 1. Deploy Greengrass V2 to a Linux machine, virtual machine or EC2 instance.
- Quickstart: 2. Initialize the Greengrass core device to satisfy the the requirements to run Docker containers using Docker Compose and Docker Hub.
- Quickstart: 3. Install **cfssl** and **yq** on the developer machine.
- Quickstart: 4. Set the AWS region in **gdk-config.json**.

## Limitations and caveats

- Platform: This component requires that the Greengrass device be running a Linux operating system. It supports all architectures supported by Greengrass itself.
- Security Scanning: Security scanning is performed using Bandit. Example execution:
- Security Scanning: bandit -r -v artifacts libs *.py

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-component-for-the-things-stack-lorawan/blob/main/README.md
- README SHA: d5faf5b7a1c452f8448728ec6d51e77453ced354
- Manifests: requirements.txt, cicd/package.json
- Sampled source files: cicd/lib/cicd-stack.ts, artifacts/config.py, artifacts/install.py, artifacts/secret.py
- Git tree state: captured
- Evidence fingerprint: e915153a7eb6d69dd51558116c02146b5e352fb8a0a8d9994041660effecf4be

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
