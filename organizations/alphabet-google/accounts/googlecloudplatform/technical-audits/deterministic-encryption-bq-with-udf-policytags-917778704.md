# GoogleCloudPlatform/deterministic_encryption_bq_with_udf_policytags

- Company: Alphabet (Google)
- Account: GoogleCloudPlatform
- Repository: https://github.com/GoogleCloudPlatform/deterministic_encryption_bq_with_udf_policytags
- Default branch: main
- Audit status: evidence_only
- Confidence: medium
- Generated: 2026-12-31T09:44:08+00:00

## Project purpose

This demo covers two use cases of User Defined Functions (UDF): 1. It shows how to use UDFs directly in a BigQuery query to encrypt/decrypt data deterministically at query time. 1. It shows how Policy Tags and Data Policies use UDF as custom Data Masking Policy routines in BigQuery, to automatically **encrypt data deterministically at query time**, while the data is stored in clear text in the BigQuery Table.

## Why this project is used

This demo covers two use cases of User Defined Functions (UDF): 1. It shows how to use UDFs directly in a BigQuery query to encrypt/decrypt data deterministically at query time. 1. It shows how Policy Tags and Data Policies use UDF as custom Data Masking Policy routines in BigQuery, to automatically **encrypt data deterministically at query time**, while the data is stored in clear text in the BigQuery Table.

## Core features

No separately supported feature list extracted.

## Technology stack

- Languages: HCL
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

- Usage: 1. **Configure Variables:** Edit the var-sample.auto.tfvars file to set values for project ID, region, key ring name, key name, user emails for Clare and Bob, and dataset/table details.
- Usage: 2. **Initialize Terraform:** Run terraform init to initialize the working directory.
- Usage: 3. **Plan and Apply:** Use terraform plan to preview the changes and terraform apply to create the resources.
- Usage: 4. **Create a wrapped DEK Tink key:** After creating all resources via terraform, run this query as the Admin (or Data Owner) in the BQ UI to obtain a wrapped key using the KMS KEK:
- Usage: FORMAT('%T', FROM_BASE64(TO_BASE64(
- Usage: KEYS.NEW_WRAPPED_KEYSET(
- Usage: 'gcp-kms://projects/PROJECT_ID/locations/GCP_REGION/keyRings/KMS_KEY_RING_ID/cryptoKeys/KMS_KEY_ID',
- Usage: 'DETERMINISTIC_AEAD_AES_SIV_CMAC_256'

## Limitations and caveats

No explicit limitations extracted; this does not mean none exist.

## Evidence and provenance

- README: https://github.com/GoogleCloudPlatform/deterministic_encryption_bq_with_udf_policytags/blob/main/README.md
- README SHA: 948ed53f88e3095a56a833b37bff1601089b8d55
- Manifests: none
- Sampled source files: none
- Git tree state: captured
- Evidence fingerprint: 990f7fba0bc85e35ef780d4b7a012e6867380dbc664518fcc012f8f37bbe0f08

## Unverified / unknown

- Semantic feature and architecture interpretation is pending.
- Framework, database, runtime and infrastructure require direct evidence.

> Evidence-only output; not a complete semantic, source-code, security or runtime audit. Configure model credentials for semantic interpretation.

---

Generated from upstream repository evidence; verify source links before relying on interpretations.
