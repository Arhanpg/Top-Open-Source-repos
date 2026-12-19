# awslabs/aws-cloudformation-iam-policy-validator

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-cloudformation-iam-policy-validator
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-19T19:03:12+00:00

## Project purpose

A command line tool that takes a CloudFormation template, parses the IAM policies attached to IAM roles, users, groups, and resources then runs them through IAM Access Analyzer for basic policy validation checks and for custom policy checks. Note that a charge is associated with each custom policy check. For more details about pricing, see IAM Access Analyzer pricing.

## Why this project is used

A command line tool that takes a CloudFormation template, parses the IAM policies attached to IAM roles, users, groups, and resources then runs them through IAM Access Analyzer for basic policy validation checks and for custom policy checks. Note that a charge is associated with each custom policy check. For more details about pricing, see IAM Access Analyzer pricing.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: .
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: cfn_policy_validator/main.py, cfn_policy_validator/__init__.py, cfn_policy_validator/application_error.py, cfn_policy_validator/argument_actions.py

## Setup and usage

- Getting Started: Python 3.9+ is supported.
- Getting Started: pip install cfn-policy-validator
- Getting Started: cfn-policy-validator validate --template-path ./my-template.json --region us-east-1
- Getting Started: Interactive workshop that walks through use of the cfn-policy-validator tool in a CI/CD pipeline:
- Getting Started: https://workshops.aws/card/Integrating%20IAM%20Access%20Analyzer

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-cloudformation-iam-policy-validator/blob/main/README.md
- README SHA: 6340be80253fad22918bfe7ab76484c8158f349f
- Manifests: requirements.txt, setup.py
- Sampled source files: cfn_policy_validator/main.py, cfn_policy_validator/__init__.py, cfn_policy_validator/application_error.py, cfn_policy_validator/argument_actions.py
- Git tree state: captured
- Evidence fingerprint: aedbcc5754656f57fccfab135e30e2236abd8bfabf68ea4656ec848508a4f36e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
