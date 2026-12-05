# awslabs/amazon-ebs-permission-analyzer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/amazon-ebs-permission-analyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-05T14:58:49+00:00

## Project purpose

The EBS Permission Analyzer is an automated tool designed to identify IAM policies within your AWS account that contain the ‘ec2:CreateVolume’ or ‘ec2:CopySnapshot’ actions. This tool is particularly useful for organizations managing EBS volumes and snapshots, assisting in identifying policies that may necessitate review or modification to ensure appropriate access control in accordance with the recent announcement of enhanced resource-level permissions for following actions:

## Why this project is used

The EBS Permission Analyzer is an automated tool designed to identify IAM policies within your AWS account that contain the ‘ec2:CreateVolume’ or ‘ec2:CopySnapshot’ actions.

## Core features

- Automated scanning of IAM policies across your AWS account.: Automated scanning of IAM policies across your AWS account.
  - Evidence: README.md#Key Features
- Option to scan for 'ec2:CreateVolume' or 'ec2:CopySnapshot' actions.: Option to scan for 'ec2:CreateVolume' or 'ec2:CopySnapshot' actions.
  - Evidence: README.md#Key Features
- Detection of both inline and managed policies across IAM Users, Groups & Roles.: Detection of both inline and managed policies across IAM Users, Groups & Roles.
  - Evidence: README.md#Key Features
- Comprehensive reporting of policies allowing the selected action explicitly and implicitly.: Comprehensive reporting of policies allowing the selected action explicitly and implicitly.
  - Evidence: README.md#Key Features
- Compatible with any CLI environment including AWS CloudShell.: Compatible with any CLI environment including AWS CloudShell.
  - Evidence: README.md#Key Features
- Simple execution with minimal setup.: Simple execution with minimal setup.
  - Evidence: README.md#Key Features

## Technology stack

- Languages: Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: ebs_permission_analyzer.py

## Setup and usage

- Quick Start: 1. Navigate to below URL and download the script:
- Quick Start: https://github.com/awslabs/amazon-ebs-permission-analyzer/blob/main/ebs_permission_analyzer.py
- Quick Start: 2. Make the script executable:
- Quick Start: chmod +x ebs_permission_analyzer.py
- Quick Start: 3. Execute the script:
- Quick Start: python ebs_permission_analyzer.py
- Quick Start: 4. Follow the on-screen prompts to select the action you want to scan for (CreateVolume or CopySnapshot).

## Limitations and caveats

- Security: This tool requires IAM credentials with specific permissions. Please ensure:
- Security: - Use of least privilege principles when configuring IAM permissions.
- Security: - No hardcoding of AWS credentials in the code.
- Security: - Regular rotation of AWS access keys.
- Security: - Execution in a secure environment.

## Evidence and provenance

- README: https://github.com/awslabs/amazon-ebs-permission-analyzer/blob/main/README.md
- README SHA: 766fb6aff2fd8e2764bf32c4b8589f99572b0971
- Manifests: none
- Sampled source files: ebs_permission_analyzer.py
- Git tree state: captured
- Evidence fingerprint: 3575064634144155e2989dde122003df33b32a93de24317e7c35e1b7fb1599a7

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
