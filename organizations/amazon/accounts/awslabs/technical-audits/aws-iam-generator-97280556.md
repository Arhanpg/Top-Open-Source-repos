# awslabs/aws-iam-generator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iam-generator
- Default branch: master
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:23:57+00:00

## Project purpose

Generates AWS IAM Users, Groups, Roles, and Managed Policies from a YAML configuration and Jinja2 Templates

## Why this project is used

Generate Multi-Account IAM users/groups/roles/policies from a simple YAML configuration file and Jinja2 templates.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Jinja, Shell, Dockerfile
- Frameworks/libraries: Unknown / not established
- Dependency names: jinja2, pyyaml, troposphere
- Build/package tools: Docker build configuration, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: bin/lib/__init__.py, bin/lib/config_helper.py, bin/iam_template_build.py, build.py

## Setup and usage

- Usage: usage: build.py [-h] [-c CONFIG] [-f {json,yaml}] [-o OUTPUT_PATH]
- Usage: -h, --help show this help message and exit
- Usage: -c CONFIG, --config CONFIG
- Usage: Path to config.yaml (default: ./config.yaml)
- Usage: -f {json,yaml}, --format {json,yaml}
- Usage: The CloudFormation format to use (default: json)
- Usage: -o OUTPUT_PATH, --output-path OUTPUT_PATH
- Usage: Path into which the CloudFormation templates will be

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iam-generator/blob/master/README.md
- README SHA: 0a3f4e91d164ca76ba7010187437cc022baad9bc
- Manifests: Dockerfile, requirements.txt
- Sampled source files: bin/lib/config_helper.py, bin/iam_template_build.py, build.py
- Git tree state: captured
- Evidence fingerprint: d7146c2aa6c67e6fa2ce743aaabd0fbb3c2124b982ea05270980490ea36e6251

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
