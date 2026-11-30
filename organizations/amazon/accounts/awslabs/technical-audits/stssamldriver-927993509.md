# awslabs/StsSamlDriver

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/StsSamlDriver
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-11-30T16:01:46+00:00

## Project purpose

A Python-based SAML authentication handler for AWS STS that allows you to get temporary credentials using SAML to the AWS CLI, or an application written using an AWS SDK without the need to screen scrape or emulate a browser.

## Why this project is used

A Python-based SAML authentication handler for AWS STS that allows you to get temporary credentials using SAML to the AWS CLI, or an application written using an AWS SDK without the need to screen scrape or emulate a browser.

## Core features

- Support for AWS IAM role assumption using SAML assertions: Support for AWS IAM role assumption using SAML assertions
  - Evidence: README.md#Features
- Optional AWS Management Console access: Optional AWS Management Console access
  - Evidence: README.md#Features
- Configurable session duration: Configurable session duration
  - Evidence: README.md#Features
- targets specific region: targets specific region
  - Evidence: README.md#Features
- no screen scraping or browser emulation: no screen scraping or browser emulation
  - Evidence: README.md#Features

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, bottle, requests, urllib3
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: saml_aws_environment.sh, setup.py, sts_saml_driver.py

## Setup and usage

- Installation from github: 1. Clone the repository:
- Installation from github: git clone https://github.com/awslabs/StsSamlDriver.git
- Installation from github: or if you prefer, pipx
- Installation from github: 3. install jq (optional)
- Installation from github: If you want to use the provided wrapper script to set CLI environment variables, you'll need jq.
- Installation from github: This may vary based on your package manager.
- Installation from github: Here's a few common ones to easy copy paste.
- Installation from pypi with pip: This package is also hosted on pypi can be directly installed from pypi using pip.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/StsSamlDriver/blob/main/README.md
- README SHA: 7b87d1d209100616d88577303dd80b3139275dd8
- Manifests: requirements.txt, setup.py
- Sampled source files: saml_aws_environment.sh, setup.py, sts_saml_driver.py
- Git tree state: captured
- Evidence fingerprint: 6113fcc837c17f08f2adae69b8f6c7e5dcbfc9b6d6f869b3887bde82253e8712

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
