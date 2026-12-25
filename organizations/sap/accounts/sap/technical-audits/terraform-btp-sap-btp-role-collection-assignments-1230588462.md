# SAP/terraform-btp-sap-btp-role-collection-assignments

- Company: SAP
- Account: SAP
- Repository: https://github.com/SAP/terraform-btp-sap-btp-role-collection-assignments
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-25T00:36:25+00:00

## Project purpose

This module manages role collection assignments on SAP BTPat the subaccount level.

## Why this project is used

Terraform Module for Role Collection Assignment on SAP BTP

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL, Shell
- Frameworks/libraries: Unknown / not established
- Dependency names: Unknown / not established
- Build/package tools: Unknown / not established
- Runtimes: Unknown / not established
- Databases/storage: Unknown / not established
- Infrastructure: Unknown / not established
- Platforms: Unknown / not established

## Architecture

Architecture is not interpreted in evidence-only mode. Sampled source files: .devcontainer/scripts/install-tflint.sh

## Setup and usage

No setup information established.

## Limitations and caveats

- Authentication and security: This module uses the SAP BTP provider configured by the calling root module and supports all authentication mechanisms offered by that provider. It does not require BTP_USERNAME/BTP_PASSWORD or implement its own authentication. See the provider authentication documentation for configuration and prerequisites for your selected provider version.
- Authentication and security: **Automation and CI/CD should use the provider's more secure authentication options instead of a long-lived user password:**
- Authentication and security: - Prefer short-lived JWT bearer assertions with a trusted custom identity provider, supplied at runtime through BTP_ASSERTION. Configure the identity provider's trust for the intended automation workload.
- Authentication and security: - Alternatively, use X.509 authentication with SAP Cloud Identity Services and the provider's tls_client_certificate, tls_client_key, and tls_idp_url settings. Protect the private key, use limited certificate lifetimes, and automate certificate renewal and rotation.
- Authentication and security: - For local testing and interactive desktop use, use the provider's Single Sign-On support (BTP_ENABLE_SSO=true) with MFA enforced by your identity provider. This SSO flow is not intended for CI/CD. The provider's username/password flow does not support MFA.
- Authentication and security: The executing identity requires the Subaccount Administrator role collection in the target subaccount to manage role collection assignments. This authorization requirement comes from SAP BTP and is enforced by the platform. Use a dedicated automation identity and limit its access to the subaccounts it needs to manage. A compromised identity with as
- Authentication and security: Keep passwords, tokens, and private keys out of source control and committed .tfvars files. Supply them at runtime from a protected CI secret store or secret manager, restrict access to runners and logs, and rotate or revoke credentials according to your organization's policy and immediately on suspected exposure. Environment variables are a delive

## Evidence and provenance

- README: https://github.com/SAP/terraform-btp-sap-btp-role-collection-assignments/blob/main/README.md
- README SHA: bb0f2e0cd3ab96ce7fbcd1b7bc18f5e4e366a804
- Manifests: none
- Sampled source files: .devcontainer/scripts/install-tflint.sh
- Git tree state: captured
- Evidence fingerprint: c7bdb013804e41a0203fe587d7752bc0605d44bb6114fca42d7ee359f98d3448

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
