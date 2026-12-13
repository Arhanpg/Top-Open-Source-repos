# aws-ia/terraform-aws-networkfirewall

- Company: Amazon
- Account: aws-ia
- Repository: https://github.com/aws-ia/terraform-aws-networkfirewall
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-13T09:01:05+00:00

## Project purpose

*NOTE*: For information regarding the 1.0 upgrade see our upgrade guide

## Why this project is used

Terraform module to deploy AWS Network Firewall

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Go
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: none

## Setup and usage

- Usage: To create AWS Network Firewall in your VPC, you need to provide the following information:
- Usage: - network_firewall_name = (Required|string) Name to provide the AWS Network Firewall resource.
- Usage: - network_firewall_description = (Required|string) A friendly description of the firewall resource.
- Usage: - network_firewall_policy= (Required|string) ARN of the firewall policy to apply in the AWS Network Firewall resource. Check the definition of AWS Network Firewall Policies and AWS Network Firewall Rule Groups to see how you can create firewall policies.
- Usage: - network_firewall_delete_protection = (Optional|bool) A boolean flag indicating whether it is possible to delete the firewall. Defaults to false.
- Usage: - network_firewall_policy_change_protection = (Optional|bool) To indicate whether it is possible to change the associated firewall policy after creation. Defaults to false.
- Usage: - network_firewall_subnet_change_protection = (Optional|bool) To indicate whether it is possible to change the associated subnet(s) after creation. Defaults to false.
- Usage: - network_firewall_encryption_key_arn = (Optional|string) ARN of Customer managed KMS key for data encryption. By default, AWS managed key will be used.

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/aws-ia/terraform-aws-networkfirewall/blob/main/README.md
- README SHA: 0bfff06c59001ab8de3dcdc61c295f675ddefc29
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 553709afef64931f07536198eed811a9f6f0cc53552cae4554e339f570a628d8

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
