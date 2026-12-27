# aws-ia/terraform-aws-permission-sets

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-permission-sets
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-27T08:14:01+00:00

## Project purpose

Use this module to dynamic manage AWS IAM Identity Center Permission Sets using Terraform and JSON file templates.

## Why this project is used

Use this module to dynamic manage AWS IAM Identity Center Permission Sets using Terraform and JSON file templates.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: Unknown / not established
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh

## Setup and usage

- Usage: Make sure you are logged in the AWS account where the IAM Identity Center is deployed or in the delegated administrator account.
- Usage: Create a directory to store your JSON file templates, which will include the Permission Set definitions (name, policies, assignments, etc.). When using this module, you should specify the path to this folder in the templates_path variable.
- Usage: Templates directory structure sample (e.g. **templates**):
- Usage: ├── my-permission-set.json
- Usage: └── other-permission-set.json
- Usage: Permission Set template sample (e.g. **my-permission-set.json**):
- Usage: "Name": "MyPermissionSet",
- Usage: "Comment": "This permission set will be created and assigned to the group MyGroup for all accounts within the organization.",

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-permission-sets/blob/main/README.md
- README SHA: c9eab60dadb34267c00a5ceda52869e22efe56e8
- Manifests: Makefile
- Sampled source files: .config/functional_tests/post-entrypoint-helpers.sh, .config/functional_tests/pre-entrypoint-helpers.sh, .config/static_tests/post-entrypoint-helpers.sh, .config/static_tests/pre-entrypoint-helpers.sh
- Git tree state: captured
- Evidence fingerprint: 64511c4a536b92eb5dd7812b8a015f14e1d6cc944518b245f9d7aa121c751d90

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
