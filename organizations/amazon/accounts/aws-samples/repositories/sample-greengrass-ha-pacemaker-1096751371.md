# aws-samples/sample-greengrass-ha-pacemaker

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-greengrass-ha-pacemaker](https://github.com/aws-samples/sample-greengrass-ha-pacemaker)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-greengrass-ha-pacemaker/blob/main/README.md)
- README blob SHA: f4abe0d77828d3d9817067158ffe68ac1bfaabee
- README bytes captured: 12012
- README truncated at capture limit: False
- Repository ID: 1096751371
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-09T16:14:51+00:00

### Short excerpt (up to 300 words)

> ansible-playbook playbooks/testing/test-cluster-functionality.yml -i inventory/cdk-dev-hosts ./scripts/setup-dev-env.sh && source .venv/bin/activate ┌─────────────────────────────┐ ┌─────────────────────────────┐ │ Primary ./scripts/setup-dev-env.sh && source .venv/bin/activate

### README headings

- AWS Greengrass High Availability with Pacemaker
- Quick Start
- 1. Setup Environment
- Clone and setup
- Setup development environment (installs UV, CDK, dependencies)
- 2. Prepare Greengrass and Secrets
- Setup Greengrass files (download from AWS IoT Console)
- 1. Go to AWS IoT Console > Greengrass > Core devices
- 2. Click "Set up one core device" > "Set up a device with installer download"
- 3. Name your device (e.g., "greengrass-ha-device") and create/select Thing Group
- 4. Download both files and rename them:
- - GreengrassInstaller-linux.zip → greengrass-nucleus-latest.zip (Core software)
- - greengrass-connection-kit-*.zip → greengrass-connection-kit.zip (Certificates & config)
- 5. Place renamed files in: files/greengrass/
- Configure encrypted secrets with ansible-vault
- 3. Deploy Infrastructure (AWS EC2)
- Ensure AWS CLI is configured with administrator access
- Deploy AWS infrastructure with CDK
- Generate inventory and get SSH key
- 4. Configure HA Cluster
- STEP 1: Verify system prerequisites (Required)
- STEP 2: Configure HA cluster (only after prerequisites pass)
- STEP 3: Check cluster health
- 5. Test Your Cluster
- Basic functionality test
- Failover simulation test
- Greengrass Files Explained
- **greengrass-nucleus-latest.zip** (Core Software)
- **greengrass-connection-kit.zip** (Device Identity & Configuration)
- Architecture

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Features and capabilities: Basic functionality test

> ansible-playbook playbooks/testing/test-cluster-functionality.yml -i inventory/cdk-dev-hosts

### Getting started and usage: Setup development environment (installs UV, CDK, dependencies)

> ./scripts/setup-dev-env.sh && source .venv/bin/activate

### Architecture and design: Architecture

> ┌─────────────────────────────┐ ┌─────────────────────────────┐ │ Primary

### Technology and requirements: Setup development environment (installs UV, CDK, dependencies)

> ./scripts/setup-dev-env.sh && source .venv/bin/activate

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Shell | 66,534 |
| Jinja | 66,267 |
| Python | 60,061 |
| Makefile | 11,271 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Makefile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: PyYAML, ansible, ansible-core, ansible-lint, aws-cdk-lib, black, boto3, botocore, constructs, cryptography, isort, jinja2, molecule, mypy, netaddr, paramiko, pytest, pytest-ansible, pytest-cov, pytest-xdist
- requirements.txt (capture: captured) — dependency clues: PyYAML, ansible, ansible-core, ansible-lint, boto3, botocore, cryptography, jinja2, molecule, netaddr, paramiko, pytest, pytest-ansible, requests, urllib3, yamllint
- cdk/requirements.txt (capture: captured) — dependency clues: aws-cdk-lib, boto3, constructs, jinja2, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 1
- Forks at capture: 0
- Last updated: 2025-11-15T04:12:11Z
- Last pushed: 2025-11-15T04:05:58Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-greengrass-ha-pacemaker)
- [README](https://github.com/aws-samples/sample-greengrass-ha-pacemaker/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-greengrass-ha-pacemaker/issues)
- [Releases](https://github.com/aws-samples/sample-greengrass-ha-pacemaker/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
