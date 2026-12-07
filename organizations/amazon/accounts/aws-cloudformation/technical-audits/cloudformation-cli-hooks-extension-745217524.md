# aws-cloudformation/cloudformation-cli-hooks-extension

- Company: Amazon
- Account: aws-cloudformation
- Repository: https://github.com/aws-cloudformation/cloudformation-cli-hooks-extension
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-07T15:55:31+00:00

## Project purpose

The CloudFormation CLI (cfn) allows you to author your own CFN extension providers that can be used by CloudFormation.

## Why this project is used

This CloudFormation CLI extension library provides more commands for managing and configuring your Resource Hooks.

## Core features

No separately supported feature list extracted.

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

Architecture is not interpreted in evidence-only mode. Sampled source files: src/hook_extension/__init__.py, src/hook_extension/configure_hook.py, src/hook_extension/describe_hook.py, src/hook_extension/enable_lambda_hook.py

## Setup and usage

- Installation: If you are using this package to build hook providers for CloudFormation, install the CloudFormation CLI Hooks Extension - this will automatically install the the CloudFormation CLI! A Python virtual environment is recommended.
- Installation: pip3 install cloudformation-cli-hooks-extension
- Usage: All of these commands are meant to be run from inside your pre-initialized Hooks project directory. You can initialize a new project by using the cfn init command from the CloudFormation CLI. All of the commands use the cfn hook prefix, ex. cfn hook describe.

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-cloudformation/cloudformation-cli-hooks-extension/blob/main/README.md
- README SHA: 5b5021b172b36767bb523bb2d78eb6c5a77e03cb
- Manifests: setup.py
- Sampled source files: src/hook_extension/__init__.py, src/hook_extension/configure_hook.py, src/hook_extension/describe_hook.py, src/hook_extension/enable_lambda_hook.py
- Git tree state: captured
- Evidence fingerprint: e9d93b47de653ee5622ab75e14b7b894060caf1853f21e05e1e762791e0b93ee

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
