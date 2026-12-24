# awslabs/aws-greengrass-labs-component-for-home-assistant

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-greengrass-labs-component-for-home-assistant
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-24T20:16:43+00:00

## Project purpose

Home Assistant is an open-source home automation solution.

## Why this project is used

Home Assistant packaged as an AWS IoT Greengrass component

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

Architecture is not interpreted in evidence-only mode. Sampled source files: cicd/lib/cicd-stack.ts, artifacts/install.py, artifacts/secret.py, cicd/bin/cicd.ts

## Setup and usage

- Getting Started: You can choose between two ways to get started: Quickstart or Slowstart.
- Getting Started: All scripts are compatible with Linux, Mac or Windows operating systems, provided a Bash environment is available.
- Quickstart: The **quickstart.sh** bash script is supplied to help you get going fast. It rolls the constituent steps up into a single command.
- Quickstart: Before running the script, users must deploy Greengrass V2 to a physical machine, virtual machine or EC2 instance, meeting all of the prerequisites including the requirements to run Docker containers using Docker Compose and Docker Hub. Addtionally, users must set the AWS region in **gdk-config.json**.
- Quickstart: It is not necessary to perform any Home Assistant configuration changes. Out of the box, Home Assistant will be deployed with default configuration.
- Quickstart: The Quickstart script will:
- Quickstart: 1. Install required Python packages on your developer machine.
- Quickstart: 2. Upload the default (null) secret configuration (**secrets.yaml**) to a secret in Secrets Manager, creating the secret.

## Limitations and caveats

- Platform: This component requires that the Greengrass device be running a Linux operating system. It supports all architectures supported by Greengrass itself.
- Security Scanning: Security scanning is performed using Bandit. Example execution:
- Security Scanning: bandit -r -v artifacts libs *.py

## Evidence and provenance

- README: https://github.com/awslabs/aws-greengrass-labs-component-for-home-assistant/blob/main/README.md
- README SHA: aa9d71d72daea830ab4e88ab74e26e866569ab8c
- Manifests: requirements.txt, cicd/package.json
- Sampled source files: cicd/lib/cicd-stack.ts, artifacts/install.py, artifacts/secret.py, cicd/bin/cicd.ts
- Git tree state: captured
- Evidence fingerprint: ceda53dbff14901c10b7afd9a9126a2cdb537c7bde59bff8dd930aca56980677

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
