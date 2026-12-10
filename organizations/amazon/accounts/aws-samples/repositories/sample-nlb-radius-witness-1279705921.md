# aws-samples/sample-nlb-radius-witness

- Company: Amazon
- GitHub account: [https://github.com/aws-samples](https://github.com/aws-samples)
- Mapping status: official-directory-listed
- Repository: [aws-samples/sample-nlb-radius-witness](https://github.com/aws-samples/sample-nlb-radius-witness)
- Default branch: main
- README: [Open upstream README](https://github.com/aws-samples/sample-nlb-radius-witness/blob/main/README.md)
- README blob SHA: 6b4f56b802d8a6a479ea45c6769ba4aff92d15ca
- README bytes captured: 44842
- README truncated at capture limit: False
- Repository ID: 1279705921
- Evidence state: evidence captured; manual review pending
- Manual review: manual technical interpretation pending

## Upstream description

No GitHub description supplied.

This is repository-owner metadata, not an independently verified technical summary.

## README capture

- Status: captured
- Unavailable reason: Not applicable
- Captured: 2026-12-10T09:23:01+00:00

### Short excerpt (up to 300 words)

> This application provides the **Multi-Server Support**: Monitor multiple The application is run Radius Witness is a Python 3.11 or later **Key Security Considerations:** 1.

### README headings

- RADIUS Health Check Witness
- Overview
- ⚠️ Disclaimer
- The Problem
- The Solution
- System Architecture
- Key Features
- Requirements
- Installation
- Development Setup
- Clone the repository
- Install runtime dependencies
- Install the development tooling listed under [project.optional-dependencies].dev in pyproject.toml
- Production Setup
- Install runtime dependencies (matches the Dockerfile)
- Configuration
- Configuration Precedence
- YAML Configuration
- RADIUS servers to monitor
- Credential Configuration - Choose ONE of the following options:
- Option 1: Use AWS Secrets Manager for credential management (production recommended)
- Set skip_secrets_manager to false (default) and configure secrets_manager section
- Option 2: Use direct credentials (testing/development)
- Set skip_secrets_manager to true and configure direct_credentials section
- skip_secrets_manager: true
- 
- direct_credentials:
- shared_secret: your-radius-shared-secret
- test_username: test-user
- test_password: test-password

## README section evidence excerpts

Short excerpts are selected from matching upstream README sections. They are source evidence, not generated or human-reviewed technical summaries.

### Project overview: Overview

> This application provides the

### Features and capabilities: Key Features

> **Multi-Server Support**: Monitor multiple

### Getting started and usage: Installation

> The application is run

### Architecture and design: System Architecture

> Radius Witness is a

### Technology and requirements: Requirements

> Python 3.11 or later

### Limitations and security: Security Implications

> **Key Security Considerations:** 1.

## GitHub language statistics

GitHub's Languages API reports detected source-code bytes. It does not identify frameworks or architecture by itself.

| Language | Bytes |
|---|---:|
| Python | 464,318 |
| Dockerfile | 1,068 |

## Build and dependency manifest paths

These paths were found in the default-branch tree. A manifest filename alone is not proof of a framework or runtime.

- Dockerfile (capture: captured)
- pyproject.toml (capture: captured) — dependency clues: boto3, hypothesis, mypy, pyrad, pytest, pytest-cov, pyyaml, ruff
- requirements.txt (capture: captured) — dependency clues: boto3, pyrad, pyyaml

- Manifest scan truncated by GitHub: False
- Manifest capture state: captured

## Lifecycle metadata

- Archived: False
- Fork: False
- Disabled: False
- Licence SPDX: MIT-0
- Stars at capture: 2
- Forks at capture: 0
- Last updated: 2026-08-30T12:54:32Z
- Last pushed: 2026-06-25T03:49:59Z
- Topics: Not supplied

## Required manual review

Interpret the README's purpose and capabilities; confirm framework/library claims against manifests and relevant source; inspect architecture, tests, licence, security guidance, platform constraints and maintenance status. Only then change the manual review state to README reviewed.

## Upstream links

- [Repository](https://github.com/aws-samples/sample-nlb-radius-witness)
- [README](https://github.com/aws-samples/sample-nlb-radius-witness/blob/main/README.md)
- [Issues](https://github.com/aws-samples/sample-nlb-radius-witness/issues)
- [Releases](https://github.com/aws-samples/sample-nlb-radius-witness/releases)

Capture errors: None

*Generated evidence capture only. This page is not labelled README reviewed until a human has interpreted and checked the upstream material.*
