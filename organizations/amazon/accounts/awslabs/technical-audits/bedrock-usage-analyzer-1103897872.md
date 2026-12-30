# awslabs/bedrock-usage-analyzer

- Company: Amazon
- Account: awslabs
- Repository: https://github.com/awslabs/bedrock-usage-analyzer
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-30T09:40:27+00:00

## Project purpose

This CLI tool visualizes foundation model (FM) usage in Amazon Bedrock. It calculates the tokens-per-minute/TPM and requests-per-minute/RPM. It also aggregates the FM usage across Bedrock application inference profiles and provides visibility on current usage gap towards the service quotas.

## Why this project is used

This CLI tool visualizes foundation model (FM) usage in Amazon Bedrock. It calculates the tokens-per-minute/TPM and requests-per-minute/RPM. It also aggregates the FM usage across Bedrock application inference profiles and provides visibility on current usage gap towards the service quotas.

## Core features

- account:ListRegions - List enabled AWS regions (for bedrock-usage-analyzer refresh regions, and for refresh quota-index when there is no regions.yml for the cre: account:ListRegions - List enabled AWS regions (for bedrock-usage-analyzer refresh regions, and for refresh quota-index when there is no regions.yml for the credentials' partition)
  - Evidence: README.md#Option 2: Full Feature Access (Complete)
- ec2:DescribeRegions - Fallback region listing where account:ListRegions is unavailable (for example in GovCloud); used by the same commands: ec2:DescribeRegions - Fallback region listing where account:ListRegions is unavailable (for example in GovCloud); used by the same commands
  - Evidence: README.md#Option 2: Full Feature Access (Complete)
- bedrock:ListFoundationModels - List all foundation models (for bedrock-usage-analyzer refresh fm-list): bedrock:ListFoundationModels - List all foundation models (for bedrock-usage-analyzer refresh fm-list)
  - Evidence: README.md#Option 2: Full Feature Access (Complete)
- servicequotas:ListServiceQuotas - List all Bedrock quotas (for bedrock-usage-analyzer refresh fm-quotas): servicequotas:ListServiceQuotas - List all Bedrock quotas (for bedrock-usage-analyzer refresh fm-quotas)
  - Evidence: README.md#Option 2: Full Feature Access (Complete)
- servicequotas:GetServiceQuota, servicequotas:GetAWSDefaultServiceQuota - Check every mapped quota code in each region before a code is removed as missing (for b: servicequotas:GetServiceQuota, servicequotas:GetAWSDefaultServiceQuota - Check every mapped quota code in each region before a code is removed as missing (for bedrock-usage-analyzer refresh quota-index and refresh fm-quotas)
  - Evidence: README.md#Option 2: Full Feature Access (Complete)
- bedrock:InvokeModel - Invoke Claude models for intelligent quota mapping (for bedrock-usage-analyzer refresh fm-quotas only, restricted to Claude models): bedrock:InvokeModel - Invoke Claude models for intelligent quota mapping (for bedrock-usage-analyzer refresh fm-quotas only, restricted to Claude models)
  - Evidence: README.md#Option 2: Full Feature Access (Complete)

## Technology stack

- Languages: Python, HTML, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: boto3, defusedcsv, jinja2, numpy, platformdirs, pyyaml
- Build/package tools: Python project manifest, pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: src/bedrock_usage_analyzer/__main__.py, src/bedrock_usage_analyzer/__init__.py, src/bedrock_usage_analyzer/aws/__init__.py, src/bedrock_usage_analyzer/aws/bedrock.py

## Setup and usage

- Bedrock Token Usage Statistics Calculator: [](https://pypi.org/project/bedrock-usage-analyzer/)
- Bedrock Token Usage Statistics Calculator: This CLI tool visualizes foundation model (FM) usage in Amazon Bedrock. It calculates the tokens-per-minute/TPM and requests-per-minute/RPM. It also aggregates the FM usage across Bedrock application inference profiles and provides visibility on current usage gap towards the service quotas.
- Bedrock Token Usage Statistics Calculator: The tool works in commercial AWS regions and in AWS GovCloud (US) (us-gov-east-1, us-gov-west-1); see AWS GovCloud (US) and other partitions. You can analyze a whole foundation model or pick specific application inference profiles.
- Bedrock Token Usage Statistics Calculator: While Amazon CloudWatch already provides metrics for the FMs used in Bedrock, it might not be straightforward to calculate TPM & RPM, to aggregate token usage across application inference profiles, and see how each profile contributes to usage. Also, the quota lookup needs to be done separately via AWS service quotas. With this tool, you can specif
- Bedrock Token Usage Statistics Calculator: This CLI tool can help answers:
- Bedrock Token Usage Statistics Calculator: 1. What is the usage TPM and RPM of this FM?
- Bedrock Token Usage Statistics Calculator: 2. What is the total TPM across all of Bedrock application inference profiles for that model?
- Bedrock Token Usage Statistics Calculator: 3. What project/application tags contribute the most to my usage of that model? (provided that you tag the application inference profile appropriately)

## Limitations and caveats

- Security Best Practices: 1. **Principle of Least Privilege**: Use Option 1 if you don't need to refresh metadata
- Security Best Practices: 2. **Resource Restrictions**: The bedrock:InvokeModel permission is limited to Claude models only that is used in quota mapping
- Security Best Practices: 3. **No Write Permissions**: All permissions are read-only except for model invocation
- Security Best Practices: 4. **Region Scoping**: Consider adding Condition blocks to restrict to specific regions if needed
- Default Locations (via platformdirs): | Linux | ~/.local/share/bedrock-usage-analyzer/ |
- Default Locations (via platformdirs): | macOS | ~/Library/Application Support/bedrock-usage-analyzer/ |
- Default Locations (via platformdirs): | Windows | %LOCALAPPDATA%\bedrock-usage-analyzer\ |
- Security Considerations: - **Credentials**: Never commit AWS credentials to the repository

## Evidence and provenance

- README: https://github.com/awslabs/bedrock-usage-analyzer/blob/main/README.md
- README SHA: 9a632f7fef21e216aaaea638d05938501342fc24
- Manifests: pyproject.toml, requirements.txt, setup.py
- Sampled source files: src/bedrock_usage_analyzer/__main__.py, src/bedrock_usage_analyzer/__init__.py, src/bedrock_usage_analyzer/aws/__init__.py, src/bedrock_usage_analyzer/aws/bedrock.py
- Git tree state: captured
- Evidence fingerprint: 318e70a9e011be7af4f102c7af8e97199a18864ae2a21f00d01a39af09a8764d

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
