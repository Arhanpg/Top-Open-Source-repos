# aws-samples/aft-custom-sso-assignment

- Company: Amazon
- Account: aws-samples
- Repository: https://github.com/aws-samples/aft-custom-sso-assignment
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-16T21:54:39+00:00

## Project purpose

This solution will introduce a solution that seamlessly integrates AWS Control Tower Account Factory Terraform (AFT) with Single Sign-On (SSO), enhancing large-scale account onboarding process. This innovative approach utilizes custom Lambda code to automate SSO permission set assignments, streamlining the process without requiring manual intervention from the Platform Engineering team. Spee in operation, security, and consistency are just a few advantages of this solution.

## Why this project is used

This solution will introduce a solution that seamlessly integrates AWS Control Tower Account Factory Terraform (AFT) with 3rd Party Single Sign-On (SSO) products, enhancing large-scale account onboarding process with choice of SSO while creating AWS Accounts

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Python, Shell, Jinja, Smarty
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: pip requirements file
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: aft-account-provisioning-customizations/templates/scripts/tf_ssp_validation.sh, aft-account-provisioning-customizations/terraform/lambda/aft_add_alternate_sso/__init__.py, aft-account-provisioning-customizations/terraform/lambda/aft_add_alternate_sso/aft-add-alternate-sso.py

## Setup and usage

No setup information established.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-samples/aft-custom-sso-assignment/blob/main/README.md
- README SHA: a8efeb39add5a3f61d734430830248235f89d14f
- Manifests: aft-account-provisioning-customizations/terraform/lambda/aft_add_alternate_sso/requirements.txt
- Sampled source files: aft-account-provisioning-customizations/templates/scripts/tf_ssp_validation.sh, aft-account-provisioning-customizations/terraform/lambda/aft_add_alternate_sso/aft-add-alternate-sso.py
- Git tree state: captured
- Evidence fingerprint: 7fe4d89ffaccf151ec57bd810e990abc9655979dd5947a8789f7efbbb2e46c7e

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
