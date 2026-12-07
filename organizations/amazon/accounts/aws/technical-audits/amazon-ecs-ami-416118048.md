# aws/amazon-ecs-ami

- Company: Amazon
- Account: aws
- Repository: https://github.com/aws/amazon-ecs-ami
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T02:21:29+00:00

## Project purpose

> [!IMPORTANT] > The ECS-optimized Amazon Linux 1 AMI (AL1) has reached its end-of-life (EOL) on September 15, 2025. > The ECS-optimized Amazon Linux 2 AMI (AL2) has reached its EOL on June 30, 2026, mirroring the same EOL date of the upstream Amazon Linux 2 Operating System. > We encourage customers to upgrade their applications to use Amazon Linux 2023, which includes long term support through 2029.

## Why this project is used

Packer recipes for building the official ECS-optimized Amazon Linux AMIs

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Shell, HCL, Makefile
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: amazon-ecs-logs-collector/ecs-logs-collector.sh, generate-release-notes.sh, generate-release-vars.sh, scripts/al2/install-kernel5dot10.sh

## Setup and usage

- Installation Details: The ECS logs collector is installed during the AMI build process with the following characteristics:
- Installation Details: - **Installation Location**: /opt/amazon/ecs/ecs-logs-collector.sh
- Installation Details: - **Version Tracking**: A version file is stored at /opt/amazon/ecs/ECS_LOGS_COLLECTOR_VERSION containing the git commit hash
- Installation Details: - **Permissions**: The script is executable and ready to use immediately after AMI launch
- Installation Details: - **Source**: Installed from the local script directory ./amazon-ecs-logs-collector/
- Installation Details: > For detailed usage information, visit: https://github.com/aws/amazon-ecs-logs-collector/?tab=readme-ov-file#usage

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws/amazon-ecs-ami/blob/main/README.md
- README SHA: dda3a8406a1af59e2c585085bbaecea30124b711
- Manifests: Makefile
- Sampled source files: amazon-ecs-logs-collector/ecs-logs-collector.sh, generate-release-notes.sh, generate-release-vars.sh, scripts/al2/install-kernel5dot10.sh
- Git tree state: captured
- Evidence fingerprint: 6ef6926b81b20f6f713938ae97809e55496cc6a44dda540ffe8f3b6251cbc882

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
