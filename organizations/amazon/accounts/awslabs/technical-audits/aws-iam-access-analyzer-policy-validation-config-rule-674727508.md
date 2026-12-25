# awslabs/aws-iam-access-analyzer-policy-validation-config-rule

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/aws-iam-access-analyzer-policy-validation-config-rule
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T09:22:29+00:00

## Project purpose

An AWS Config Custom Lambda Rule that uses IAM Access Analyzer policy validation to validate identity-based and resource-based policies attached to resources in your account. IAM policies are considered noncompliant if there are any validation findings returned from the Access Analyzer ValidatePolicy API.

## Why this project is used

An AWS Config Custom Lambda Rule that uses IAM Access Analyzer policy validation to validate identity-based and resource-based policies attached to resources in your account. IAM policies are considered noncompliant if there are any validation findings returned from the Access Analyzer ValidatePolicy API.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Python, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, jsonschema
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: function/__init__.py, function/base_config_handler.py, function/filters/ignore_finding_types.py, function/filters/ignore_findings_with_filter.py

## Setup and usage

- Getting Started: Deploy the CloudFormation template using the AWS CLI:
- Getting Started: git clone https://github.com/awslabs/aws-iam-access-analyzer-policy-validation-config-rule.git
- Getting Started: cd aws-iam-access-analyzer-policy-validation-config-rule
- Getting Started: aws cloudformation deploy --region us-east-1 \
- Getting Started: --stack-name iam-policy-validation-config-rule \
- Getting Started: --template-file templates/template.yaml \
- Getting Started: --capabilities CAPABILITY_IAM CAPABILITY_NAMED_IAM \
- Getting Started: --parameter-overrides RegionToValidateGlobalResources='us-east-1'

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/awslabs/aws-iam-access-analyzer-policy-validation-config-rule/blob/main/README.md
- README SHA: 066be7398791169e4db6d777cc144c8797120874
- Manifests: function/requirements.txt
- Sampled source files: function/__init__.py, function/base_config_handler.py, function/filters/ignore_finding_types.py, function/filters/ignore_findings_with_filter.py
- Git tree state: captured
- Evidence fingerprint: b04213671c40482085ec580aafd97d4078fb9890c439b4ba174dc0e657b3910f

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
