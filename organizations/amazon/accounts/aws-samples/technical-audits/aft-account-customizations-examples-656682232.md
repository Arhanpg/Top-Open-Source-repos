# aws-samples/aft-account-customizations-examples

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/aft-account-customizations-examples
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:44:07+00:00

## Project purpose

This project contains a practical use case of the AFT account customizations logic. More details about the AFT see AFT Doc

## Why this project is used

This project contains a practical use case of the AFT account customizations logic. More details about the AFT see AFT Doc

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell, Jinja, Python
- Frameworks/libraries: Unknown / not established
- Dependency names: Jinja2, boto3, jinja2-cli, requests
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: DEV/api_helpers/get_cidr.py, DEV/api_helpers/post-api-helpers.sh, DEV/api_helpers/pre-api-helpers.sh, DEV/api_helpers/update_cidr.py

## Setup and usage

- Usage: - When creating an account with this scenario (dev, hml and prd), just inform the account type correctly in the **aft-account-request** file in the **account_customizations_name** field (the account type must be exactly the same as the folder name in **aft-account-customizations**)
- Usage: - Inform the following parameters in the **aft-account-request** file **custom_fields** field
- Usage: - project = "project name" (will be concatenated to the resources name)
- Usage: - region = "region name"
- Usage: - ipamapigtw = "Execution URL of CIDR MGMT API Gateway" (Ex. "https://id-gateway.execute-api.us-west-2.amazonaws.com/v0/")
- Usage: - ipamlambda = "Name of the lambda created in the CIDR MGMT deployment"

## Limitations and caveats

- Security: See CONTRIBUTING for more information.

## Evidence and provenance

- README: https://github.com/aws-samples/aft-account-customizations-examples/blob/main/README.md
- README SHA: 0eb7c24eddcca5d62b109cd0e47c27a751d1e18f
- Manifests: DEV/api_helpers/python/requirements.txt, HML/api_helpers/python/requirements.txt, PIPELINE/api_helpers/python/requirements.txt, PRODUCTION/api_helpers/python/requirements.txt
- Sampled source files: DEV/api_helpers/get_cidr.py, DEV/api_helpers/post-api-helpers.sh, DEV/api_helpers/pre-api-helpers.sh, DEV/api_helpers/update_cidr.py
- Git tree state: captured
- Evidence fingerprint: 53007972d00612d23b92fe23c04515d0432482c927ea24f250ea9c9ff6315932

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
